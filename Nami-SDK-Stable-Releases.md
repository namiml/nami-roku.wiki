# Changelog

# 1.4 (September 5, 2023)

## New Features
- Add `registerAvailableCampaignsHandler` to `NamiCampaignManager`
- Add `registerDeeplinkActionHandler` to `NamiPaywallManager`
- Paywall template support for determining whether to disable a product button if it is a currently purchased plan

## Bug Fixes
- Fix issue with passing in product groups on certain templates


# 1.3 (September 1, 2023)

## New Features
- Add `registerAvailableCampaignsHandler` to `NamiCampaignManager`
- Add `registerDeeplinkActionHandler` to `NamiPaywallManager`
- Paywall template support for determining whether to disable a product button if it is a currently purchased plan

## Bug Fixes
- Fix issue with passing in product groups on certain templates

# 1.1 (August 28, 2023)

## Enhancements
- Add PAGE_CHANGE events to paywall action handler
- Removed `OnPaywallScreenDismissed`. To dismiss, call `m.namiPaywallManager.callFunc("dismiss")`. Use `registerCloseHandler` on `NamiPaywallManager` to handle paywall close callbacks.
- Updated the sample app  to demonstrate new dismiss behavior

## Bug Fixes
- Resolve crash when trying to launch a campaign before SDK is ready
- Fix to ensure `SHOW_PAYWALL`, `CLOSE_PAYWALL` events are firing
