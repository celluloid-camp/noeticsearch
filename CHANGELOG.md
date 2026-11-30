# Changelog

## [0.1.9](https://github.com/celluloid-camp/noeticsearch/compare/v0.1.8...v0.1.9) (2026-11-30)


### Bug Fixes

* **seo:** add Google Search Console site verification meta tag ([#70](https://github.com/celluloid-camp/noeticsearch/issues/70)) ([1e89bef](https://github.com/celluloid-camp/noeticsearch/commit/1e89bef45299bf312ed47ae19ad16cba0f9b757c))

## [0.1.8](https://github.com/celluloid-camp/noeticsearch/compare/v0.1.7...v0.1.8) (2026-11-30)


### Bug Fixes

* **about:** credit Quiztr.com as developer and keep referrer on about links ([#69](https://github.com/celluloid-camp/noeticsearch/issues/69)) ([97fe8d3](https://github.com/celluloid-camp/noeticsearch/commit/97fe8d3decbaeaea6d0293ca1ce12bc40b531953))
* **infra:** run postgres as uid 70 to skip gosu hang on kernel 7.0.0-42 ([#65](https://github.com/celluloid-camp/noeticsearch/issues/65)) ([4a9376a](https://github.com/celluloid-camp/noeticsearch/commit/4a9376a536481e826374268d7ecdcf8a7f188a65))

## [0.1.7](https://github.com/celluloid-camp/noeticsearch/compare/v0.1.6...v0.1.7) (2026-09-18)


### Features

* update GitHub Actions to use Ubuntu 26.04 for release and build jobs ([3d5d225](https://github.com/celluloid-camp/noeticsearch/commit/3d5d225b1f8ed82bd1a784c6137cee89cf2fc82d))

## [0.1.6](https://github.com/celluloid-camp/noeticsearch/compare/v0.1.5...v0.1.6) (2026-09-18)


### Features

* update references to Context212 in About and Privacy pages, correcting links and text for consistency ([c72b460](https://github.com/celluloid-camp/noeticsearch/commit/c72b46059163d4c4cfb0a77427ff8c97580375c2))

## [0.1.5](https://github.com/celluloid-camp/noeticsearch/compare/v0.1.4...v0.1.5) (2026-09-18)


### Features

* migrate from docker to k3s configuration. ([c7bf0b3](https://github.com/celluloid-camp/noeticsearch/commit/c7bf0b3ed1234a71bdf5c65c09aa29681fe86796))

## [0.1.4](https://github.com/celluloid-camp/noeticsearch/compare/v0.1.3...v0.1.4) (2026-07-10)


### Features

* add PostgreSQL backup and restore script in stack-backup.yml for containerized environments ([e9dea9a](https://github.com/celluloid-camp/noeticsearch/commit/e9dea9a60b56045d891825ad9401de32c72d05c8))
* enhance Traefik configuration for HTTPS support and add ACME email in .env.sample ([4a65758](https://github.com/celluloid-camp/noeticsearch/commit/4a65758e0da971d654e32c8b62c51abf163fdf52))


### Bug Fixes

* add validation for BACKUP_DATABASE_URL to prevent use of pooled endpoints in PostgreSQL backup script ([4271abc](https://github.com/celluloid-camp/noeticsearch/commit/4271abc975c239bfb3f99ca1cc1c8c3829416d79))
* improve connection validation for BACKUP_DATABASE_URL in PostgreSQL backup script, adding retry logic and error handling ([43ef157](https://github.com/celluloid-camp/noeticsearch/commit/43ef157e77d4b21f1814f3e7b29453f2645d3b20))

## [0.1.3](https://github.com/celluloid-camp/noeticsearch/compare/v0.1.2...v0.1.3) (2026-07-09)


### Features

* remove GitHub OAuth credentials from .env.sample and env.ts; update auth.ts to eliminate GitHub social provider configuration ([e3d0ec3](https://github.com/celluloid-camp/noeticsearch/commit/e3d0ec311610d26a094da8471cde7f8ce548a9df))

## [0.1.2](https://github.com/celluloid-camp/noeticsearch/compare/v0.1.1...v0.1.2) (2026-07-03)


### Features

* update stack configuration to include Redis service and adjust PostgreSQL volume path; enhance NoeticSearch app with new image reference ([b866186](https://github.com/celluloid-camp/noeticsearch/commit/b8661866d262263545d816807403cb5820de9689))

## [0.1.1](https://github.com/celluloid-camp/noeticsearch/compare/v0.1.0...v0.1.1) (2026-07-03)


### Features

* Add About, Privacy, and Terms pages with structured layouts and content for user information ([a866fd5](https://github.com/celluloid-camp/noeticsearch/commit/a866fd5e41bd1c17f160be9a65613217c644f4c6))
* Add agentation package and implement AppLayout with search context ([0130345](https://github.com/celluloid-camp/noeticsearch/commit/0130345e2cd836c34b740cb2a5d5cf8528aa2f51))
* add Docker support with Dockerfile, .dockerignore, and stack configuration ([70b5337](https://github.com/celluloid-camp/noeticsearch/commit/70b5337e0ea8662d5e2bbc048b562ec19d18b634))
* add edit, delete, and share actions to transcription panel caption items ([cac7d2e](https://github.com/celluloid-camp/noeticsearch/commit/cac7d2e66534e9c077d8a59bbea28c23fccea1d5))
* Add folder-based video organization ([deaf46b](https://github.com/celluloid-camp/noeticsearch/commit/deaf46bfc3ac35a4fa9cb508e51f2efb39b98ebc))
* add import process management and UI enhancements ([8cf4d93](https://github.com/celluloid-camp/noeticsearch/commit/8cf4d93af5a565d2e2cbd3740066a2a5c3ee996c))
* Add internationalization support and enhance video catalog features ([fa1f37c](https://github.com/celluloid-camp/noeticsearch/commit/fa1f37c8f32a3c746d071d226977e9dfbb9862da))
* Add loading component for import process and enhance VideoCatalogSkeleton with improved layout and skeleton elements ([3363b36](https://github.com/celluloid-camp/noeticsearch/commit/3363b36318657807e501100f4bfc1647f3a6685a))
* Add motion library and enhance search functionality ([c2f2e1d](https://github.com/celluloid-camp/noeticsearch/commit/c2f2e1d20baec4e7d06411cb6247c5987b384449))
* add MySearch layout, loading state, and catalog components for user-specific search results; enhance UI with new search card components ([2d4acdd](https://github.com/celluloid-camp/noeticsearch/commit/2d4acddf88ef8709c5690f848338536f5e99bc26))
* Add new library layout and enhance UI components with internationalization support ([7c150b2](https://github.com/celluloid-camp/noeticsearch/commit/7c150b26a6124da1ee0847b74274828cbb64bc0c))
* add Organoesis logo and link to the home page ([fc702fd](https://github.com/celluloid-camp/noeticsearch/commit/fc702fdfd1a32ea95980dc16a8d4559cb603563a))
* add progress tracking to transcription status and update related components ([1232253](https://github.com/celluloid-camp/noeticsearch/commit/1232253ec130e682eab20169e906aa54a31e41aa))
* add SearchLoading component for improved user experience during search operations and update hero card link to point to search page ([e1bfe85](https://github.com/celluloid-camp/noeticsearch/commit/e1bfe856c7ddfa8480695dbc2a18b2b467570c4a))
* Add thumbnail support to captions and enhance UI components ([5f73605](https://github.com/celluloid-camp/noeticsearch/commit/5f7360590b09ad9a4f36662eabf3489e1675c474))
* add user-specific search history retrieval and enhance home page layout ([b0e9a4d](https://github.com/celluloid-camp/noeticsearch/commit/b0e9a4d41c7e03c4d27d87f0e137198ea0c5ecd4))
* allow users to edit AI-generated transcription in full-screen modal ([2d0194d](https://github.com/celluloid-camp/noeticsearch/commit/2d0194df34ddf1b471d39411c7e7826bda333619))
* Create folders and video_folders tables with relationships ([e86e797](https://github.com/celluloid-camp/noeticsearch/commit/e86e797e71b921232f3689755565ac58b9c6e524))
* Enhance folder and video management features ([412d47b](https://github.com/celluloid-camp/noeticsearch/commit/412d47bf57b69b37632ccc3e03590e1d6511a4ca))
* enhance legal pages with translations and links ([bcc3054](https://github.com/celluloid-camp/noeticsearch/commit/bcc305484720d8c8f6d8da83371ac78cc81909ad))
* Enhance PeerTube instance authentication and UI components ([2133e97](https://github.com/celluloid-camp/noeticsearch/commit/2133e973916624922e47531071e5587395b5d196))
* enhance PeerTube instance management with addition and removal functionality ([27bfe8d](https://github.com/celluloid-camp/noeticsearch/commit/27bfe8d6944ac45c7c513b082c62d56177a4a75b))
* enhance PeerTube video search functionality with user-specific options and improved UI components ([bbeeb94](https://github.com/celluloid-camp/noeticsearch/commit/bbeeb94800e4294b803f586dd14625721fb9255c))
* Enhance project configuration and add new features ([49f3230](https://github.com/celluloid-camp/noeticsearch/commit/49f32302e941e27faad0ec6047faca44f329e38e))
* Enhance search functionality and update dependencies ([08d4ad0](https://github.com/celluloid-camp/noeticsearch/commit/08d4ad0195730a41948f0f2c5c074cb9f34762f4))
* Enhance search functionality and update dependencies ([58639e6](https://github.com/celluloid-camp/noeticsearch/commit/58639e65038d54cd510b23ea85c49ead55edf747))
* Enhance video and search functionalities ([3393d49](https://github.com/celluloid-camp/noeticsearch/commit/3393d49822e5134685012faa963833e026efba96))
* Enhance video editing dialog with thumbnail synchronization and improve search functionality ([3749665](https://github.com/celluloid-camp/noeticsearch/commit/3749665eebeece3e957ad9f3a113a242bd385068))
* Enhance video handling with chapter support and error management ([899709a](https://github.com/celluloid-camp/noeticsearch/commit/899709a7db53e3782026b5a0fa68fbc4459ffbf3))
* enhance video search functionality with full-text search on captions, titles, and descriptions; improve UI components for search results ([d96dd69](https://github.com/celluloid-camp/noeticsearch/commit/d96dd69901027b85f97ef123789ab308a4b8e740))
* **export:** add missing columns, i18n, UTF-8 BOM, sort order, and pending state ([6b7db68](https://github.com/celluloid-camp/noeticsearch/commit/6b7db68d143b1f9f3f1b3c8842aeb330e4537373))
* Folder-based video organization ([0bfda07](https://github.com/celluloid-camp/noeticsearch/commit/0bfda07a6a53dbee6fc1186d3c3303423ed11caa))
* implement chapter and speaker management features, including create, update, and delete functionalities; enhance UI for chapter editing and speaker actions ([4d5906c](https://github.com/celluloid-camp/noeticsearch/commit/4d5906ccfd3b69f8223d0e2678577dbfc4d5f189))
* Implement search functionality and enhance video catalog ([8cf8931](https://github.com/celluloid-camp/noeticsearch/commit/8cf89314f43ceedc33097d5fa97b6cc31e580c2d))
* implement user-specific video access controls and enhance video player functionality ([d441a2e](https://github.com/celluloid-camp/noeticsearch/commit/d441a2ef499a2cb773a2cb3a4f5be1fc911b275f))
* Implement video import workflow with status tracking ([858f57d](https://github.com/celluloid-camp/noeticsearch/commit/858f57d777929363dcd230b036001e0a99be7524))
* improve export dialog with new columns, i18n, UTF-8 BOM, pending state, and sort order ([5fdb859](https://github.com/celluloid-camp/noeticsearch/commit/5fdb859bd4df4cadc197c4ece123c409e9c93ee9))
* Integrate search history and enhance video management ([f06303c](https://github.com/celluloid-camp/noeticsearch/commit/f06303c008c91b78ee0a29459a7f939070753fc6))
* Integrate transcription functionality with workflow support, including new database schema and UI components for managing transcriptions ([fd6fc03](https://github.com/celluloid-camp/noeticsearch/commit/fd6fc03a4028a5ea52ac984953bf8b9321810db2))
* Introduce About and Privacy pages with layout enhancements and update font configurations ([9a63e22](https://github.com/celluloid-camp/noeticsearch/commit/9a63e228f356266c565b0b4cf59f0387bb418f43))
* refactor caption search functionality to utilize new parsing and searching methods; improve error handling and streamline keyword processing ([7e44f07](https://github.com/celluloid-camp/noeticsearch/commit/7e44f07a06e5bb84bb3d190affceb8b6a55be25c))
* Update component structure and enhance functionality ([c9b89af](https://github.com/celluloid-camp/noeticsearch/commit/c9b89af067617554846d14e796e8fa492baf674b))
* Update configuration and enhance video handling ([0d22638](https://github.com/celluloid-camp/noeticsearch/commit/0d2263852e9b54d61155f4e31b5d2035a4826162))
* Update dependencies and enhance layout configuration ([e1a7f4d](https://github.com/celluloid-camp/noeticsearch/commit/e1a7f4de2366ed113c9bf3f7e7777ef192deffda))
* Update import functionality to handle video IDs as strings, enhance UI with translations, and improve user feedback messages ([545e4cf](https://github.com/celluloid-camp/noeticsearch/commit/545e4cf683f11c3ac988950fce0ba1a627cdd7b2))
* Update trustedOrigins to include additional Vercel project URLs for enhanced deployment support ([2c0d126](https://github.com/celluloid-camp/noeticsearch/commit/2c0d1263139d6a46892a1cfbf44a10bbfc8de6db))


### Bug Fixes

* Clean up JSON formatting in journal and snapshot files ([e0d975e](https://github.com/celluloid-camp/noeticsearch/commit/e0d975ead8ca59d8e40ee8b364fc704ea34fa293))
* remove duplicate import of useTranslations in export-search-dialog component ([5af57a7](https://github.com/celluloid-camp/noeticsearch/commit/5af57a74757ba72dca5a1265cb8bec3cee39f8cf))
* update "advancedSearch" label to "New Search" in English and French translations ([111d9da](https://github.com/celluloid-camp/noeticsearch/commit/111d9dade92af61ea315ecbcc8bca010fe0349e0))
* update transcription labels for clarity in English and French translations ([e2f886b](https://github.com/celluloid-camp/noeticsearch/commit/e2f886bffabde7db3dad386c826d2fc623c20a51))
* Update trustedOrigins to include Vercel URL dynamically ([8fcd4cb](https://github.com/celluloid-camp/noeticsearch/commit/8fcd4cbf039f5fe24440e6f217f5234e84955c48))
