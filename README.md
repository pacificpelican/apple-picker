# apple-picker

A software tool for accountancy by [Dan McKeown](http://danmckeown.info) and [Alta Redwood](http://altaredwood.work), intended for small and medium-sized businesses.

This is a legacy application. The descriptions below are based on a source review, not a complete functional or accounting audit.

## Getting started

The project uses Node.js and npm. It was built with Next.js 5 and React 16; no supported Node.js version is specified, so compatibility with current Node.js releases has not been established.

```sh
npm install
npm run dev
```

Open [http://localhost:3005](http://localhost:3005). Set `PORT` to change the server port. `npm run build` builds the Next.js application; `npm start` starts the custom server in production mode after a build. The `start` script uses Unix-style environment variable assignment and does not work unchanged in Windows' default shells.

## Features

- Enter and view expenses, revenue, accounts payable and receivable, invoices, taxes, mileage, and time worked.
- Track clients, prospects, pitches, and interactions, including links between some records. Time entry includes a timer and an option to create a receivable.
- Display individual invoice printouts, summaries for expense, revenue, time, and mileage, and tabular data views.
- Browse records with the object browser and Desk; use the associated edit and delete interfaces to change records.
- Set an organization name in Settings. The active name is also stored in browser local storage.

Useful entry points include `/Simplewrite` for data entry, `/Simpleread` for data views, `/Totals` for summaries, `/Desk` for browsing records, and `/Settings` for the organization name. Individual components in [pages](pages) also serve as Next.js routes; the home page and navigation link to additional views.

## Architecture and data

- [server.js](server.js) starts a custom Koa server, mounts the `/api/1` routes, and passes other requests to Next.js. The server defaults to port 3005.
- [pages](pages) contains both Next.js pages and reusable React components. Form wrappers generally delegate to lower-case components that collect data and call the API. Chart pages fetch records for display; the newer `*chart2` pages use [withChart.js](pages/withChart.js) and spreadsheet components.
- The server uses LokiJS and stores the main accounting collections in `db/accountsdb.json`, creating collections as needed. Records have randomly generated `locator` values; invoices also have an `invoiceLocator`. Generic database routes can address other JSON databases under `db`.
- The active organization is read from browser local storage; organization records are also written to the database. Back up the database file and browser-local settings separately. `db/accountsdb.json` is ignored by Git.
- [store.js](store.js) contains an older Redux store implementation, but the current organization components use browser storage instead.

## API overview

The API is an internal, legacy interface in [server.js](server.js), not a documented stable contract. Parameters are embedded in URL paths rather than JSON request bodies. For exact fields and response handling, consult the route definitions.

| Purpose | Routes |
| --- | --- |
| List accounting records | `GET /api/1/get{expenses,revenue,payables,receivables,invoices,miles,time,clients,prospects,pitches,interactions,taxes}/org/:org/limit/:limit` |
| Create records | `GET /api/1/addexpense/...`, `addrevenue`, `addtime`, `addmiles`, `addreceivable`, `addinvoice`, `addpayable`, `addclient`, `addprospect`, `addpitch`, `addinteraction`, and `addtax` |
| Create using POST | `POST` variants exist for `addmiles`, `addprospect`, `addpitch`, and `addinteraction`; their values are still in the URL |
| Organization | `GET /api/1/updateorg/date/:paydate/name/:orgname` and `GET /api/1/getorgs/limit/:limit` |
| Generic browsing | `GET /api/1/getdbdata/object/:obj`, `GET /api/1/getdbdata/db/:db/object/:obj`, and a tuple variant ending in `/tuple/:tuple` |
| Generic editing | `GET` or `POST /api/1/updatedata/db/:db/object/:obj/[tuple/:tuple/]objprop/:objprop/objkey/:objkey/newval/:newval` |
| Generic deletion | `POST /api/1/deletedata/db/:db/object/:obj/tuple/:tuple` |
| Invoice printout | `GET /api/1/getinvoice/org/:org/locator/:theid` |

Braces and brackets in this table describe alternatives, not literal URL characters. List responses generally use the `object-array-converter` array format, whose entries have a `value` property; individual routes may return different shapes.

### Important limitations

- Several list routes accept `org` and `limit` but do not apply them; the organization name is not an access-control boundary.
- Many writes use GET requests, and even POST writes put data in URLs. Long or special-character-containing fields may cause problems; [toDo.md](toDo.md) records an incomplete migration to POST. URLs and record contents are also logged.
- Database reads and writes are callback-based, but several API handlers respond before those callbacks finish. Responses can be stale or acknowledge a write before it is saved.
- The invoice endpoint currently returns the first cached invoice rather than selecting the requested locator. Check printouts carefully.
- No authentication or authorization is apparent in the server routes. Do not expose this server or real financial data to an untrusted network without a security and reliability review.
- There is no test script in [package.json](package.json). Features and calculations should be verified before relying on them for accounting.

## Relationship to Quarter

[Quarter](https://github.com/pacificpelican/quarter) is a related accounting application, not a direct Git fork in the locally inspected histories: the repositories have no shared reachable commits. Quarter commit `e0947df` (July 22, 2019) explicitly describes importing the apple-picker accounting feature set through the kiwi-knife project. The apple-picker checkout reviewed here ends on July 10, 2019; Quarter's reviewed checkout continues through August 11, 2019. The projects have many corresponding components, but have since diverged.

| Area | apple-picker | Quarter |
| --- | --- | --- |
| Application | Next.js and Koa web app | Create React App UI, also packaged with Electron |
| Data | Server-side LokiJS JSON file, accessed via Koa routes | LokiJS in browser storage, accessed directly by the UI; its accounting components use the `seisdb` database |
| Core workflows | Accounting, mileage, time, clients and prospect tracking, invoice printout, browse/edit/delete | The same broad categories, adapted to a tabbed desktop/browser UI |
| Reporting | Separate expense, revenue, time and mileage summaries | Adds Scorecard with revenue, expenses and unadjusted income, plus an all-data JSON viewer/export interface |
| Other features | Server-backed generic database routes | Adds a browser-local notepad and a Settings message fetched from Sanity |

### Potential improvements to bring back

- **Invoice selection:** Quarter's invoice printout looks up `invoiceLocator` in its local database, instead of always returning the first cached invoice as apple-picker's endpoint does. This is a concrete candidate for an apple-picker fix, but Quarter's browser storage implementation cannot be copied directly into the Koa server.
- **Reporting and export:** Quarter added Scorecard in commit `b725b2c` and an all-data view subsequently. Commit `eaaf52e` corrected that view to read the interactions and taxes collections; this fixes Quarter's own new export feature, rather than an equivalent existing apple-picker feature. Its displayed totals and export should still be independently validated.
- **Presentation and editing:** Quarter includes later tab navigation, scoped form styles, and revised browsing/edit/delete interfaces. These are useful references, but require adaptation to apple-picker's routing and server APIs.

The data stores are separate and their record shapes and identifiers should be compared before attempting any migration. This comparison is based on source and local Git history, not an exhaustive regression test; later dates alone do not establish that every Quarter behavior is better or correct. Dependency review and upgrades remain separate work.

Originally scaffolded with [create-next-app](create-next-app-info.md).
