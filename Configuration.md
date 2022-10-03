**Virtual Secretary** is designed to require as little programming as possible while still retaining the full potential of Python should you need it. The configuration is done by using declarative `settings.ini` files and templated Python filters. 

An example configuration is provided in the repository in the `examples` folder, you can copy it somewhere and start editing it.

*Note : only the IMAP emails connectors are implemented for now*.

## Configuration file structure

Let's say your configuration base folder is called `config` for simplicity. It should contain at least a subfolder `common`, for global filters, and an email folder that you can call whatever you want. You may add as many subfolders as you want and name them as you want, only the `common` on is mandatory and folders will be processed in alphabetical order.

Each subfolder (except `common`) should contain a `settings.ini` file containing the credentials (server, login, password) for all your IMAP, SMTP, CardDAV, CalDAV and MySQL accounts. Each folder can be set for at most one account for each protocol, if you need to configure a "one to many" or a "many to one" kind of situation, you have to manage each input -> output combination in a separate subfolder.

The subfolders contain the filters, which are Python files named with 2 digits declaring their execution priority (`00` runs first, `99` runs last), then get the name of the trigger protocol (`imap`, `carddav`, `caldav`), then finally the mnemonic name of the filter and the extension `.py`. The trigger protocol is the one that provides the content for filtering and actions. For example, if `imap` is set as the trigger, each filter will be run for each email and actions will be dispatched from there. 

That should leave you with something like : 

* `/config/`:
  * `/common/`:
    * `00-imap-spam.py`
    * `01-imap-urgent.py`
  * `/me/`:
    * `settings.ini`
    * `03-imap-family.py`
    * `04-imap-banks.px`
  * `/pro/`:
    * `settings.ini`
    * `03-imap-colleagues.py`
    * `04-imap-clients.py`
