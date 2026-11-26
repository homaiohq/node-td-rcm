# About versions

## Unreleased

- Fix the order of the `SaleOfSecurities` zones in the R2 export: `AK` (R230) is now written before `AN` (R231).
Files generated with both values set had them swapped in previous versions.

## 0.3.5

- Fix the published package: `lib` was excluded by `.npmignore` in 0.3.0 to 0.3.4.
The package now ships only `lib/` and `types/`.

## 0.3.1 to 0.3.4

Packaging and documentation publishing only, no change to the library.

- Upgrade dev dependencies and generate the docs with jsdoc 4.
- Document `SaleOfSecurities` in the README.
- Fix the docs deployment script and normalize `package.json` with `npm pkg fix`.

## 0.3.0

First version published as `@homaiohq/td-rcm`. Versions up to 0.2.0 were published as `td-rcm`.

- Update to the 2025 specification (`documentation/td-rcm-r25_v1.0.pdf`): records are now 800 characters long instead of 430 and the R2 zones are re-segmented.
No backward compatibility with the previous format.
- `RCM.toFile` now writes UTF-8 instead of latin1, as required by the new specification.
- Adding implementation of `R2Amount.js.saleOfSecurities` (R230 - R231), use the new type `{SaleOfSecurities}`.
- Validation now accepts accented characters (U+00C0 to U+00FF) in addition to 0x20 to 0x7E.
- New helper `formatAddressToDGFIP` to format a standard address to the specification.
- The package is now native ESM, with a CommonJS build (`lib/index.cjs`) and TypeScript declarations (`types/`).
- `RCM.addRecipient` accepts an optional `r4` and `r2` is now optional.
- R1 `recipient.siret` must be numeric. Address `streetNumber` accepts `0` and `additionalStreetNumber` accepts `' '`.

## 0.2.0

- T0 now writes the issuer SIREN in zone T013.
- R1 `birth` is now optional and is only validated when `recipientType` is `2`.

## 0.1.0

- R1 and R2 now use objects in constructors to simplify the addition of new blocks.
No backward compatibility.
- Adding implementation of 2018 `R2Amount.js.crowdfundingProducts`, use the new type `{CrowdfundingProducts}`.

## 0.1.0-beta.4

Ready with following implementation:

RCM + T0
- Initialize with D0 and add Rx blocks
- build RCM final output

D0 Blocks (issuer)
- issuerIndicativeArea `{}`
- issuerAddress

R1 blocks (recipient)
- recipientIndicativeArea `{RecipientIndicativeArea}`
- recipientType `{Object}`
- recipient `{Object}`
- birth `{Object}`
- recipientAddress `{RecipientAddress}`

R2 blocks (amount)
- amountIndicativeArea `{AmountIndicativeArea}`
- taxCredit `{TaxCredit}`
- incomeSubjectToIncomeTax `{IncomeSubjectToIncomeTax}`
- fixedIncomeProducts `{FixedIncomeProducts}`
- fees `{Fees}`

