---
name: service-layer-best-practices
description: Core rules for Apex service classes covering sharing context, data-access mode (USER_MODE/SYSTEM_MODE), instance vs static state, exception handling, and naming. Use when writing or reviewing any Apex service layer code.
---

# Service Layer Best Practices

## Description
Five rules that keep Apex services reusable, secure, testable, and honest about failures.

## When to use
- Writing or reviewing a class that holds business logic called by triggers, batches, Flows, or controllers.
- Reviewing a pull request that touches sharing keywords, `WITH USER_MODE`, `catch (Exception)`, or static fields in a service.

## The rules

### 1. Entry points declare sharing; services inherit it
Trigger handlers, controllers, batches, and Flow actions own the sharing decision. A service core should be `inherited sharing`.

- **Do** declare `with sharing` / `without sharing` explicitly on entry points, and comment why when using `without sharing`.
- **Don't** hard-code `with sharing` in a reusable service: a caller needing another context cannot reuse it, and nothing in the call can change it (a method runs with the keyword of the class that defines it).

### 2. Sharing and data-access mode are separate controls
- The class keyword controls **record sharing** only (OWD, roles, sharing rules).
- `WITH USER_MODE` / `AccessLevel.USER_MODE` enforces **CRUD, FLS, and sharing**, overriding the class keyword.
- `WITH SYSTEM_MODE` skips CRUD/FLS but **keeps the class's sharing**.
- Statements with no mode follow the class API version: system mode at 66.0 and earlier, user mode at 67.0 and later.

| Class | Mode | Use for |
|---|---|---|
| `with sharing` | `USER_MODE` | Acting exactly as the user (UI actions) |
| `with sharing` | `SYSTEM_MODE` | Automation on visible records, writing fields the user cannot edit |
| `without sharing` | `SYSTEM_MODE` | Rules that must reach every record |
| `without sharing` | `USER_MODE` | **Avoid.** `USER_MODE` brings sharing back |

- **Do** declare the keyword on every class and the mode on every statement. That makes behavior identical across API versions.
- **Do** replace `WITH SECURITY_ENFORCED` with `WITH USER_MODE` (it does not compile at 67.0+).
- **Don't** name a variable `accessLevel`: Apex is case-insensitive and it hides the `AccessLevel` type. Use `dataAccess`.
- **Don't** pick `SYSTEM_MODE` and expect it to bypass sharing.

### 3. Prefer instances with state over static code
Static methods cannot be declared in interfaces, overridden, passed as values, or stubbed in tests, so they push teams into `@TestVisible` test backdoors.

- **Do** use static only for platform signatures (`@AuraEnabled`, `@InvocableMethod`, `@future`, `@RestResource`), transaction-wide guards, and pure stateless helpers.
- **Do** compute state once per instance at construction, and inject test personas through a `@TestVisible` constructor.
- **Don't** compute permission flags in static initializers: they freeze for the whole transaction, even under `System.runAs`.
- **Don't** add `simulateXxx` static flags to production code.

### 4. Never swallow exceptions
- **Do** surface failures per record with `record.addError(...)`, or propagate (optionally wrapped in a domain exception with the cause).
- **Don't** write `catch (Exception e) { log(e); }` and carry on. The caller sees a success, the transaction commits bad data, and the log is the only trace. Logging is not handling.
- Whether to suppress an error is the caller's decision.

### 5. Name business operations, not trigger events
- **Do** use names like `syncEmailPreferences(contacts, priorValues)`.
- **Don't** use `BeforeUpdate`, `AfterInsert`, or `Trigger` in service class or method names, or implement trigger interfaces in services. Name parameters for meaning (`priorValues`, not `oldMap`).
- Document side effects: "Records are changed in memory; the caller saves them."

## Few-shot example: before and after

```apex
// DON'T
public with sharing class ContactService {
    private static Boolean isAdmin = PermissionHelper.hasPermission('Admin_Access');
    @TestVisible private static Boolean simulateFailure = false;

    public static void syncEmailPreferencesBeforeUpdate(List<Contact> contacts, Map<Id, Contact> oldMap) {
        try {
            // ... mutate contacts
        } catch (Exception e) {
            Logger.error(e); // failure looks like success
        }
    }
}
```

```apex
// DO
public inherited sharing class ContactPreferenceProcessor {
    public class PreferenceException extends Exception {}

    private final Boolean isAdmin;
    private final AccessLevel dataAccess;

    public ContactPreferenceProcessor() {
        this(PermissionHelper.hasPermission('Admin_Access'), AccessLevel.USER_MODE);
    }

    @TestVisible
    private ContactPreferenceProcessor(Boolean isAdmin, AccessLevel dataAccess) {
        this.isAdmin = isAdmin;
        this.dataAccess = dataAccess;
    }

    /** Records are changed in memory; the caller saves them. */
    public void syncEmailPreferences(List<Contact> contacts, Map<Id, Contact> priorValues) {
        for (Contact c : contacts) {
            try {
                applyPreference(c, priorValues.get(c.Id));
            } catch (Exception e) {
                c.addError(e.getMessage());   // surfaced per record
            }
        }
    }

    private void applyPreference(Contact c, Contact prior) { /* ... */ }
}
```

## Few-shot example: test structure

```apex
@IsTest
private class ContactPreferenceProcessorTest {
    @IsTest
    static void syncEmailPreferences_nonAdmin_surfacesErrorOnRecord() {
        Contact c = new Contact(LastName = 'Test', Email = 'a@example.com');
        insert c;

        ContactPreferenceProcessor svc =
            new ContactPreferenceProcessor(false, AccessLevel.SYSTEM_MODE); // injected persona, no backdoor

        Test.startTest();
        svc.syncEmailPreferences(new List<Contact>{ c }, new Map<Id, Contact>{ c.Id => c });
        Test.stopTest();

        System.assert(c.hasErrors() == false, 'Expected no errors for a valid record');
    }
}
```

## Review checklist
- [ ] Every class declares a sharing keyword; every query/DML declares a mode.
- [ ] Services are `inherited sharing`; entry points declare intent.
- [ ] No blanket `catch (Exception)` that continues silently.
- [ ] No trigger-event words in service names.
- [ ] Static only where the platform requires it; no test-only flags in production code.
