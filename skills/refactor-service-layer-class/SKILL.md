---
name: refactor-service-layer-class
description: Low-risk procedure for refactoring an existing static Apex service using extract-and-delegate, preserving the public facade, signatures, and sharing keyword, then adopting the interface package later. Use when a legacy service must serve a new caller or sharing context.
---

# Refactoring Existing Service Layer Classes

## Description
Open up a legacy `with sharing`, all-static service to new callers (for example, a `without sharing` one) without changing anything for existing callers. Two steps, never combined: a faithful move, then a design upgrade.

## When to use
- An existing service must run in another sharing context or data-access mode.
- A static service blocks testing, or has `simulateXxx` production flags.
- You want to adopt the interface-package architecture on a class with many existing callers.

## Step 1: Extract and delegate (faithful move)
1. Copy the logic into a new `inherited sharing` class (e.g. `OpportunityProcessor`).
2. Turn the original (`OpportunityService`) into one-line static delegates with identical class name, method names, and signatures. Keep its `with sharing` keyword.
3. The new caller uses `OpportunityProcessor` from its own `without sharing` class.
4. Keep the original API version. Raising it switches plain statements to user mode, sharing included.

```
existing callers -> OpportunityService (with) -> OpportunityProcessor (inherited) = with sharing, as today
new caller (without sharing) -> OpportunityProcessor (inherited)                 = without sharing
```

### Why the risk is low
- Compiler checks every Apex caller; a drifted signature fails the deployment.
- Existing tests run unchanged against the preserved facade.
- Existing callers keep today's sharing because the facade stays `with sharing`.
- Check non-compiler links first: `@AuraEnabled`, `@InvocableMethod`, and handler class names stored as strings in custom metadata. Don't rename those classes.

### Watch for hidden `USER_MODE`
`WITH USER_MODE`, `as user`, and `AccessLevel.USER_MODE` enforce the running user's sharing even inside an `inherited sharing` class called from `without sharing`. Moving the class alone will not give the new caller wider access. **Before promising it, search the class for all three.** Resolve in Step 2.

### Preserving static test flags
If tests set static flags on the facade, keep one source of truth with a proxy property:

```apex
// Processor: source of truth. Public, not @TestVisible: the facade is production code.
public static Boolean simulateLookupFailure = false;

// Facade: proxy
@TestVisible
private static Boolean simulateLookupFailure {
    get { return OpportunityProcessor.simulateLookupFailure; }
    set { OpportunityProcessor.simulateLookupFailure = value; }
}
```
- Target the processor in the accessors. Inside an accessor, the property's own name means its backing storage, so `set { simulateLookupFailure = value; }` compiles but writes to a copy nobody reads.
- `@TestVisible` relaxes `private` for tests only, not for another production class.

## Step 2: Adopt the interface package (backlog, separate change)
- Convert the processor into the `Api` + `InheritedSharing` + `WithSharing` + `WithoutSharing` package with a constructor-set `AccessLevel` (see the `new-service-layer-class` skill). This gives the new caller system-mode queries while existing callers keep `USER_MODE` through the facade.
- Move permission flags and test backdoors into instance state with constructor injection; delete the proxies.
- Declare the keyword on every class and a mode on every statement; then raise the API version as a tested change.
- Facade delegates become `new OpportunityProcessor.WithSharing().…` until callers migrate.

## Do
- Move logic, don't rewrite it. Reduce risk first, then improve design.
- Keep facade names, signatures, and static-call style identical.
- Replace blanket `catch (Exception)` only in Step 2, as a deliberate behavior change.
- Know the net's limits: the compiler proves linkage, not behavior. Tests with `System.assert(true)` are a weak net for behavior changes.

## Don't
- Don't change the facade's sharing keyword.
- Don't combine the move with behavior changes or API version bumps.
- Don't rename handler or controller classes referenced by string.
- Don't assume `inherited sharing` alone delivers wider access.

## Few-shot example: Step 1

```apex
// BEFORE
public with sharing class OpportunityService {
    public static void assignOwners(List<Opportunity> opps) {
        // ... logic, including: [SELECT Id FROM Account WHERE Id IN :ids WITH USER_MODE]
    }
}
```

```apex
// AFTER step 1
public inherited sharing class OpportunityProcessor {
    public static void assignOwners(List<Opportunity> opps) {
        // ... identical logic moved verbatim
    }
}

public with sharing class OpportunityService {
    public static void assignOwners(List<Opportunity> opps) {
        OpportunityProcessor.assignOwners(opps);
    }
}
```

```apex
// New caller
public without sharing class OpportunityBatchRunner {
    public void run(List<Opportunity> opps) {
        OpportunityProcessor.assignOwners(opps); // note: embedded USER_MODE still applies until step 2
    }
}
```

## Few-shot example: parity test structure

```apex
@IsTest
private class OpportunityServiceTest {
    @IsTest
    static void assignOwners_viaFacade_matchesExpectedOwner() {
        Opportunity opp = new Opportunity(
            Name = 'Test', StageName = 'Prospecting', CloseDate = Date.today().addDays(30));
        insert opp;

        Test.startTest();
        OpportunityService.assignOwners(new List<Opportunity>{ opp });   // existing entry point, unchanged
        Test.stopTest();

        System.assertEquals(UserInfo.getUserId(), opp.OwnerId, 'Facade behavior must be unchanged');
    }

    @IsTest
    static void facadeAndProcessor_produceSameResult() {
        Opportunity viaFacade = new Opportunity(Name = 'A', StageName = 'Prospecting', CloseDate = Date.today());
        Opportunity viaProcessor = viaFacade.clone(false);

        OpportunityService.assignOwners(new List<Opportunity>{ viaFacade });
        OpportunityProcessor.assignOwners(new List<Opportunity>{ viaProcessor });

        System.assertEquals(viaFacade.OwnerId, viaProcessor.OwnerId, 'Delegation must not change behavior');
    }
}
```

## Review checklist
- [ ] Facade class name, method names, signatures, keyword, and API version unchanged.
- [ ] Processor is `inherited sharing`; logic moved verbatim.
- [ ] Searched for `WITH USER_MODE`, `as user`, `AccessLevel.USER_MODE` before promising wider access.
- [ ] Static test flags proxied with a single source of truth.
- [ ] Existing tests pass unchanged.
