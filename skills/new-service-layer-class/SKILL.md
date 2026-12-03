---
name: new-service-layer-class
description: Architecture template for a new Apex service - an Api interface, an inherited sharing core, and WithSharing/WithoutSharing delegating wrappers with a constructor-set AccessLevel. Use when creating a new service class.
---

# New Service Layer Class Architecture

## Description
A single-file "interface package" that lets each caller choose its sharing context and data-access mode, with the compiler enforcing that every context exposes every operation.

## When to use
- Creating a new service (`AccountService`, `OpportunityService`, etc.) that more than one entry point may call.
- Any service where some callers need user-level security and others need to reach all records.

## Structure
```
AccountService.cls
├─ interface Api                 the contract (every context must implement all methods)
├─ class InheritedSharing        the ONLY place business logic lives
├─ class WithSharing             delegates; enforces the user's sharing
└─ class WithoutSharing          delegates; ignores sharing
```

## Do
- Make the outer class `abstract inherited sharing`: it is never instantiated and works like a package. Call sites read `new AccountService.WithSharing()`.
- Put business logic only in `InheritedSharing`; keep its methods non-`virtual`.
- **Delegate, don't `extends`.** A `with sharing` subclass does not change the sharing of inherited methods, and a forgotten override still compiles. Delegation through `Api` fails to compile if a wrapper misses a method.
- Fix the `AccessLevel` at construction. Defaults: `USER_MODE`, except `WithoutSharing`, which defaults to `SYSTEM_MODE`. Name the field `dataAccess`.
- Write one static query per mode so field lists stay compiler-checked; pass the mode as a value to DML (`Database.update(rows, false, dataAccess)`).
- Keep transaction-wide state (re-entry guards, constants) static in the outer class; inner classes cannot declare static members.
- Comment every `WithoutSharing` use with the business rule that requires it.

## Don't
- Don't put logic in the wrappers.
- Don't add per-call overloads such as `process(records, true)`: one context per instance.
- Don't accept a `Boolean` for mode; pass `AccessLevel`.
- Don't combine `WithoutSharing` with `USER_MODE`: it re-applies sharing.
- Don't use trigger-event names in the `Api`.

## Few-shot example: the package

```apex
public abstract inherited sharing class AccountService {

    @TestVisible private static Boolean isRunning = false; // transaction-wide guard

    public interface Api {
        void normalizeNames(List<Account> accounts);
        List<Account> findDuplicates(Set<String> names, Set<Id> excludedIds);
    }

    public inherited sharing class InheritedSharing implements Api {
        private final AccessLevel dataAccess;
        private final Boolean isUserMode;

        public InheritedSharing() { this(AccessLevel.USER_MODE); }
        public InheritedSharing(AccessLevel dataAccess) {
            this.dataAccess = dataAccess == null ? AccessLevel.USER_MODE : dataAccess;
            this.isUserMode = this.dataAccess == AccessLevel.USER_MODE;
        }

        /** Accounts are changed in memory; the caller saves them. */
        public void normalizeNames(List<Account> accounts) {
            for (Account a : accounts) {
                if (a.Name != null) { a.Name = a.Name.trim(); }
            }
        }

        public List<Account> findDuplicates(Set<String> names, Set<Id> excludedIds) {
            if (isUserMode) {
                return [SELECT Id, Name FROM Account
                        WHERE Name IN :names AND Id NOT IN :excludedIds WITH USER_MODE];
            }
            return [SELECT Id, Name FROM Account
                    WHERE Name IN :names AND Id NOT IN :excludedIds WITH SYSTEM_MODE];
        }
    }

    public with sharing class WithSharing implements Api {
        private final InheritedSharing service;
        public WithSharing() { this(AccessLevel.USER_MODE); }
        public WithSharing(AccessLevel dataAccess) { service = new InheritedSharing(dataAccess); }

        public void normalizeNames(List<Account> accounts) { service.normalizeNames(accounts); }
        public List<Account> findDuplicates(Set<String> names, Set<Id> excludedIds) {
            return service.findDuplicates(names, excludedIds);
        }
    }

    public without sharing class WithoutSharing implements Api {
        private final InheritedSharing service;
        public WithoutSharing() { this(AccessLevel.SYSTEM_MODE); }
        public WithoutSharing(AccessLevel dataAccess) { service = new InheritedSharing(dataAccess); }

        public void normalizeNames(List<Account> accounts) { service.normalizeNames(accounts); }
        public List<Account> findDuplicates(Set<String> names, Set<Id> excludedIds) {
            return service.findDuplicates(names, excludedIds);
        }
    }
}
```

## Choosing a context at the call site

| Caller needs to... | Construct | Sharing | CRUD/FLS |
|---|---|---|---|
| Act exactly as the user | `new AccountService.WithSharing()` | yes | yes |
| Automate visible records, write fields the user can't edit | `new AccountService.WithSharing(AccessLevel.SYSTEM_MODE)` | yes | no |
| Reach every record | `new AccountService.WithoutSharing()` | no | no |
| Keep the calling service's sharing | `new AccountService.InheritedSharing(dataAccess)` | caller's | per mode |

```apex
public with sharing class AccountTriggerHandler {
    private static void deduplicate(List<Account> accounts) {
        // Without sharing: duplicate check must reach accounts the running user cannot see.
        AccountService.Api svc = new AccountService.WithoutSharing();
        svc.findDuplicates(namesOf(accounts), idsOf(accounts));
    }
}
```

## Few-shot example: test structure

```apex
@IsTest
private class AccountServiceTest {
    @IsTest
    static void normalizeNames_trimsWhitespace() {
        List<Account> accounts = new List<Account>{ new Account(Name = '  Acme  ') };
        new AccountService.WithSharing().normalizeNames(accounts);
        System.assertEquals('Acme', accounts[0].Name);
    }

    @IsTest
    static void findDuplicates_withoutSharing_seesRecordsOwnedByOthers() {
        User owner = createStandardUser('owner');
        User viewer = createStandardUser('viewer');
        System.runAs(owner) { insert new Account(Name = 'Acme'); }

        System.runAs(viewer) {
            Integer withSharing = new AccountService.WithSharing()
                .findDuplicates(new Set<String>{ 'Acme' }, new Set<Id>()).size();
            Integer withoutSharing = new AccountService.WithoutSharing()
                .findDuplicates(new Set<String>{ 'Acme' }, new Set<Id>()).size();
            System.assertEquals(0, withSharing, 'Private OWD hides the record');
            System.assertEquals(1, withoutSharing, 'WithoutSharing reaches it');
        }
    }

    private static User createStandardUser(String alias) {
        Profile p = [SELECT Id FROM Profile WHERE Name = 'Standard User' LIMIT 1];
        return new User(Alias = alias, Email = alias + '@example.com', LastName = alias,
            Username = alias + System.now().getTime() + '@example.com',
            ProfileId = p.Id, EmailEncodingKey = 'UTF-8', LanguageLocaleKey = 'en_US',
            LocaleSidKey = 'en_US', TimeZoneSidKey = 'America/Los_Angeles');
    }
}
```

## Packaging
Default to one file. Split into `AccountService.cls`, `AccountServiceWithSharing.cls`, `AccountServiceWithoutSharing.cls` only if the core is large, needs top-level statics, or wrappers are owned or deployed separately. The rules stay the same.
