# trellis-simple-sync
Ansible playbooks for Trellis database and uploads sync.\
Just copy and run without any extra configuration.

## Installation
1. Copy `database.yml` and `uploads.yml` files into Trellis root folder
2. Copy `bin/sync.sh` files into Trellis bin folder
3. (Optional) Add `db-backup-*.sql.gz` to your Bedrock `.gitignore` file

## Usage
Run `./bin/sync.sh <environment> <site name> <type> <mode>`

* Available `<type>` options: `uploads`, `database`, `all`
* Available `<mode>` options: `push`, `pull`
* The `push` is for upload data from development and update selected environment, and the `pull` for download data from selected environment and update development.
* `uploads` sync is not destructive, it only adds or update new files, don't delete missing files.
* On every database sync a datetimed backup `db-backup-YYYYMMDDTHHMMSS.sql.gz` is saved before import data.

## Aliases
You can use alias for a shorter or more intuitive commands

* staging - stag - s
* production - prod - p
* database - db
* uploads - media
* push - up
* pull - down

Examples:\
`./bin/sync.sh stag example.com db up`\
`./bin/sync.sh prod example.com media down`\
`./bin/sync.sh prod example.com all up`

## Skipping GUIDs

By default URLs are also replaced in the GUID column. Modifying GUIDs on a site already live in production can have unwanted effects (e.g. feed readers showing old posts as new), so in that case you can skip the GUID column with `--extra-vars "skip_guids=true"`.

Example:\
`./bin/sync.sh prod example.com db up --extra-vars "skip_guids=true"`

## Development VM (Lima / Vagrant)

Commands on development run inside the VM, it is detected automatically:

* **Lima** ([trellis-cli](https://github.com/roots/trellis-cli) `trellis vm`): used when `.trellis/lima/inventory` exists. Commands run with `trellis vm shell`.
* **Vagrant**: used otherwise. Commands run with `vagrant ssh`.

You can force it with `--extra-vars "dev_vm=lima"` or `--extra-vars "dev_vm=vagrant"`.\
The development VM must be running when you sync the database or pull uploads, otherwise the sync aborts before changing anything.

If you use the trellis-cli virtualenv, run the script with `trellis exec`:\
`trellis exec ./bin/sync.sh stag example.com db down`

## Notes
* Requires the Ansible version installed by current Trellis (`ansible` package, which includes the `ansible.posix` collection). Tested with ansible-core 2.15, 2.17 and 2.22.
* Replace Elementor urls on database sync (if installed).
* On every database sync a `db-backup-YYYYMMDDTHHMMSS.sql.gz` file is automatically created inside destination environment Bedrock folder. In development, if you don't want it to be saved in the repository:
    * You can add `db-backup-*.sql.gz` to your Bedrock `.gitignore` file
    * Or you can comment `PULL > Backup development database` task on `database.yml`

## Changelog

### Unreleased
* Update tasks for the Ansible version used by current Trellis (ansible-core 2.19+): FQCN modules, `ansible_facts`, `delegate_to: localhost`.
* Fix database backup name when Trellis has `inject_facts_as_vars = False`.
* GUIDs are replaced by default, skip them with `skip_guids=true`.
* Elementor tasks no longer hide real command errors.
* Uploads sync skips facts gathering (faster).
* `sync.sh` hides skipped tasks for a cleaner output.
* Lima VM support (trellis-cli `trellis vm`), Vagrant still supported ([#10](https://github.com/creame/trellis-simple-sync/issues/10)).
* Abort early with a clear message if the development VM is not running.

### 2022
* Elementor flush CSS after database and uploads sync.
* Option to skip GUID column on search-replace.

### 2021
* Email domain replaces.
* Pass extra variables to playbooks.
* Split DB export and gzip to prevent out of memory errors on big databases.
* Faster `wp` commands skipping plugins & themes.

### 2019
* Datetimed database backups.
* Replace Elementor urls on database sync (if installed).

### 2018
* Initial release.
* `all` type option, protocol-relative urls replace and cache flush after database sync.

## Contribute
* Anyone is welcome to contribute to the plugin.
* Please merge (squash) all your changes into a single commit before you open a pull request.

## License
MIT

## Credits
© 2018 [Creame](https://crea.me).
Heavily inspired by [trellis-database-uploads-migration](https://github.com/valentinocossar/trellis-database-uploads-migration) and [trellis-db-push-and-pull](https://github.com/hamedb89/trellis-db-push-and-pull).

Special thanks to [the Roots team](https://roots.io/about/) whose [Trellis](https://github.com/roots/trellis) make this project possible.
