# TD/RCM ifu generator

**T**ransfert des **d**éclarations de **r**evenus de **c**apitaux **m**obiliers par procédé informatique

[![npm](https://img.shields.io/npm/dt/@homaiohq/td-rcm.svg)](https://www.npmjs.com/package/@homaiohq/td-rcm) [![npm](https://img.shields.io/npm/v/@homaiohq/td-rcm.svg)](https://www.npmjs.com/package/@homaiohq/td-rcm) [![license](https://img.shields.io/github/license/@homaiohq/node-td-rcm.svg)](https://github.com/@homaiohq/node-td-rcm/blob/master/LICENSE.md)

## Install

```JavaScript
npm i @homaiohq/td-rcm
```

## Usage

```js

import {
  IndicativeArea,
  IssuerAddress,
  D0Issuer,
  RecipientAddress,
  R1Recipient,
  TaxCredit,
  FixedIncomeProducts,
  CrowdfundingProducts,
  IncomeSubjectToIncomeTax,
  R2Amount,
  RCM
} from '@homaiohq/td-rcm';

const indicativeArea = new IndicativeArea({
  year: '2016',
  siret: '12345678912345',
  type: 1
});

/*
  Article déclarant D0
 */
const issuerAddress = new IssuerAddress({
  zipCode: '75009',
  streetNumber: '42',
  streetName: 'Rue des loutres',
  officeDistributor: 'Paris',
  issuanceDate: '20161224'
});

const d0 = new D0Issuer(indicativeArea.issuer({socialReason: 'Loutre SAS'}), issuerAddress);
/* */

/*
  Article Bénéficiaire R1
 */
const r1 = new R1Recipient({
  recipientIndicativeArea: indicativeArea.recipient({ recipientCode: 'B' }),
  recipientType: 2,
  recipient: {
    familyname: 'Henry',
    firstnames: 'Mattéo',
    sex: 2
  },
  birth: {
    year: 1980,
    month: 5,
    day: 22,
    departementCode: '69',
    city: 'Lyon'
  },
  recipientAddress: new RecipientAddress({
    zipCode: '75009',
    officeDistributor: 'Paris'
  })
})
/* */

/*
  Article Montant R2
 */
const taxCredit = new TaxCredit({AD: 9});
const fixedIncomeProducts = new FixedIncomeProducts({AR: 38});
const crowdfundingProducts = new CrowdfundingProducts({KR: 78, KS: 2});
const incomeSubjectToIncomeTax = new IncomeSubjectToIncomeTax({BU: 38});
const saleOfSecurities = new SaleOfSecurities({AN: 666, AK: 999});


const r2 = new R2Amount({
  amountIndicativeArea: indicativeArea.amountR2(),
  taxCredit,
  incomeSubjectToIncomeTax,
  fixedIncomeProducts,
  crowdfundingProducts
  saleOfSecurities,
  // ...
});
/* */

const rcm = new RCM(d0, {
  fullname: 'Robert Patron',
  phone: '0123456789',
  email: 'robert@patron.com'
});

rcm.addRecipient(r1, r2);

try {
  const ex = rcm.export(true);
}
catch (e) {
  console.log(e)
}

```

## Implemented items

We only implemented what we needed:

R3, R4 are not implemented

Don't hesitate to pull-request new block ;)

## Releases

`.github/workflows/publish.yml` publishes to the npm registry using
[npm trusted publishing](https://docs.npmjs.com/trusted-publishers) (GitHub Actions OIDC, no token
stored in the repository). It runs on every `v*` tag push.
It refuses to run on anything but the `v<package.json version>` tag, or when that version already exists on npm.

One-time setup, on npmjs.com, package **Settings → Trusted Publisher → GitHub Actions**:

| Field                | Value         |
| -------------------- | ------------- |
| Organization or user | `homaiohq`    |
| Repository           | `node-td-rcm` |
| Workflow filename    | `publish.yml` |
| Environment name     | *(empty)*     |
| Allowed actions      | `npm publish` |

To cut a release, rename the `## Unreleased` section of `CHANGELOG.md` to the new version, commit, then:

```sh
npm version patch        # or minor / major; commits and creates the v* tag
git push --follow-tags   # the tag push triggers publish.yml
```
