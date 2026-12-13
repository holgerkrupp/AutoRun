# AutoRun: Integration definitions

Only capabilities demonstrated by the checked-in product and its target configuration are in scope. Verify the changed integration against the actual entry point instead of assuming platform parity.

## Capability evidence

These are declarations, not proof of provisioning, runtime success, App Review approval or production availability.

- [AutoRun-AppStore.entitlements](../AutoRun/AutoRun-AppStore.entitlements)
- [AutoRun-iOS-AppStore.entitlements](../AutoRun/AutoRun-iOS-AppStore.entitlements)
- [AutoRun-iOS.entitlements](../AutoRun/AutoRun-iOS.entitlements)
- [AutoRun.entitlements](../AutoRun/AutoRun.entitlements)
- [AutoRunWatch.entitlements](../AutoRun/AutoRunWatch.entitlements)

Observed entitlement keys include `com.apple.developer.aps-environment`, `com.apple.developer.icloud-services`, `com.apple.security.app-sandbox`, `com.apple.security.files.user-selected.read-only`.

## Definition required for a new integration

Record the user entry point; supported target and build type; input/output and data owner; permissions, secrets and retention; whether the action reads or writes; denial, offline and cancellation behavior; and an automated and real-device or service validation step as applicable. Never place secrets or personal fixture data in documentation. Treat App Intents, Shortcuts, MCP, widgets, Handoff and deep links as opt-in work, not requirements or enabled features.
