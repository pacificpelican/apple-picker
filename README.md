# apple-picker

<img src="apple-picker-logo.svg" alt="Industrial apple picker with an angled ladder reaching into an apple tree" width="560">

A software tool for accountancy by [Dan McKeown](http://danmckeown.info) and [Alta Redwood](http://altaredwood.work), intended for small and medium-sized businesses.

Licensed under the [ISC License](LICENSE).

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

## Relationship to Kiwi Knife and Quarter

The relationship is a round trip, rather than a simple apple-picker-to-Quarter fork:

1. **April-May 2019:** [Quarter](https://github.com/pacificpelican/quarter) started as an Electron/Create React App object browser. Its commit `e26f493` introduced local persistence; that snapshot identifies itself as version 0.5.0.
2. **July 16:** [kiwi-knife](https://github.com/pacificpelican/kiwi-knife) started with commit `81d321f`, described as based on Quarter 0.5.0. Its README also calls the product Quarter. Of 40 matching file paths in those two snapshots, 39 have identical Git blobs.
3. **July 16-22:** Kiwi Knife progressively incorporated apple-picker's accounting forms and views into that browser-storage app. For example, `a184827` explicitly credits apple-picker for the time feature; `372dc03` changes invoice lookup, and `8a14f6e` changes the stored record shape and Desk editing.
4. **July 22:** Quarter commit `e0947df` describes importing the apple-picker accounting feature set via Kiwi Knife 0.9.7. Comparing that commit with the final Kiwi Knife checkout (`80a870d`), 105 of 116 matching paths have identical blobs.
5. **July 23-August 11:** Quarter continued with schema-related fixes, UI changes, Scorecard/export, and other features. The apple-picker checkout reviewed here ends on July 10, Kiwi Knife on July 22, and Quarter on August 11, 2019.

The local repositories have no shared reachable Git commits between any pair. The commit messages and matching files support copying/importing code, not a Git merge or a single linear fork. The original Quarter and apple-picker also share object-browser/Desk ideas attributed in source comments to Seis and related projects; their full provenance has not been traced here.

| Area | apple-picker | Kiwi Knife 0.9.7 | Quarter 0.11.3 |
| --- | --- | --- | --- |
| Application | Next.js and Koa web app | Create React App and Electron, with accounting tabs and separate browser/edit routes | Same desktop/browser base, with broader tab navigation |
| Data | Server-side LokiJS JSON file accessed through Koa | UI accesses LokiJS browser storage directly, primarily `seisdb` for accounting | Same browser-storage approach; separate from apple-picker's database |
| Core workflows | Accounting, mileage, time, clients and prospect tracking, invoice printout, browse/edit/delete | Ports the same broad accounting categories and browser/edit/delete tools | Continues those categories with further UI and schema changes |
| Reporting and notes | Separate expense, revenue, time and mileage summaries | Spiral notes and viewer; no Scorecard | Adds Scorecard and an all-data JSON viewer/export interface; replaces Spiral in navigation with a local-storage notepad |
| Settings | Organization name and server-side organization records | Organization name in local storage | Organization name in local storage; adds a Settings message fetched from Sanity |

### Changes and caveats worth investigating

- **Invoice selection originated in Kiwi Knife:** its `372dc03` adds lookup by `invoiceLocator`, and Quarter retains the approach. Apple-picker's endpoint instead returns the first cached invoice. This is a concrete fix candidate, but it needs a server-side implementation and tests rather than a direct copy of browser-storage code.
- **Form lookups and schema:** Kiwi Knife `e8b69ab` adapted dropdowns to its local data API, but the later record-shape change left some forms reading `value[0]`. Quarter `6f26ad9` updates those accesses to `value` in several forms, including the pitch and time dropdowns. Apple-picker already uses `value` in those examples, so this is a fix for a Kiwi/Quarter migration regression, not evidence of the same missing fix in apple-picker.
- **Time and linked records:** Kiwi Knife `8b1a576` adapted optional receivable creation for time entries to browser storage. Apple-picker already has that option through its own API; the implementation is different, not necessarily a new feature to port.
- **Reporting and export:** Quarter added Scorecard in `b725b2c` and an all-data view subsequently. `eaaf52e` corrected that new view to read interactions and taxes; it is not a fix for an equivalent existing apple-picker feature. Validate totals and export before reuse.
- **UI and editing:** Kiwi Knife introduced local Desk editing and deletion; Quarter subsequently revised deletion, tab navigation, and form styling. These are useful references, but need adaptation to apple-picker's routing and server APIs.
- **Incomplete ports remain:** Kiwi Knife still has some old API calls and stale `value[0]` accesses. Both Kiwi Knife and Quarter retain `*chart2` files importing a missing `withChart` module, although their main accounting tabs use the older charts. Quarter's organization form also still attempts an apple-picker API request after setting local storage. Do not assume a copied component is ready to use.

The data stores are separate and their record shapes and identifiers should be compared before attempting any migration. This comparison is based on source and local Git history, not an exhaustive regression test; later dates alone do not establish that every behavior works or is better. Dependency review and upgrades remain separate work.

Originally scaffolded with [create-next-app](create-next-app-info.md).
