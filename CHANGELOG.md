## Unreleased

## 2.2.0

- Updated types.
- Added templated parameters for interfaces that use named slots.
- Fixed missing `*` value for some properties accepting multiple values (such as `ApiQueryTokensParams.type` or `ApiBlockParams.namespacerestrictions`).

## 2.1.0

- Updated types.
- Added JSdoc to interfaces and properties.
- Fixed some extensible enumerated types being too specific, specifically:
    - Codex icons (such as `ApiQueryCodexIconsParams.names`),
    - Content formats (such as `ApiEditPageParams.contentformat`),
    - Content models (such as `ApiEditPageParams.contentmodel`),
    - Language codes (such as `ApiSetPageLanguageParams.lang`),
    - Tags (such as `ApiTagParams.add`),
    - User groups (such as `ApiUserrightsParams.add`), and
    - User rights (such as `ApiQueryAllUsersParams.aurights`).
- Fixed `ApiFeedRecentChangesParams.tagfilter` allowing string arrays.

## 2.0.0

- Initial release after split from `types-mediawiki`. No changes in code (same as `types-mediawiki` v1.10.11).
