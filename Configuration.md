**Virtual Secretary** is designed to require as little programming as possible while still retaining the full potential of Python should you need it. The configuration is done by using declarative `settings.ini` files and templated Python filters. 

An example configuration is provided in the repository in the `examples` folder, you can copy it somewhere and start editing it.

*Note : only the IMAP emails connectors are implemented for now*.

## Configuration file structure

Let's say your configuration base folder is called `config` for simplicity. It should contain at least a subfolder `common`, for global filters, and an email subfolder that you can call whatever you want. You may add as many subfolders as you want and name them as you want, only the `common` on is mandatory and subfolders will be processed in alphabetical order.

Each subfolder (except `common`) should contain a `settings.ini` file containing the credentials (server, login, password) for all your IMAP, SMTP, CardDAV, CalDAV and MySQL accounts. Each folder can be set for at most one account for each protocol, if you need to configure a "one to many" or a "many to one" kind of situation, you have to manage each input -> output combination in a separate subfolder. `settings.ini` files should look like that : 

```ini
[imap]
user = me@server.com
password = XXXXXXXX
server = mail.server.com
entries = 20
```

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

## Email filters 

A basic email filter can be found in `examples/me@server.com/02-imap-invoice.py`. Here is the structure : 
```python
GLOBAL_VARS = globals()
mailserver = GLOBAL_VARS["mailserver"]
filtername = GLOBAL_VARS["filtername"]

def filter(email) -> bool:
  return "invoice" in [email.body["text/plain"].lower(), email.header["Subject"].lower()]

def action(email):
  email.move("INBOX.Invoices")

mailserver.get_mailbox_emails("INBOX")
mailserver.filters(filter, action, filtername)
```

Let's analyse how it's written:

```python
GLOBAL_VARS = globals()
mailserver = GLOBAL_VARS["mailserver"]
filtername = GLOBAL_VARS["filtername"]
```
is mandatory to get the mail server from the main script `main.py`. The mail server contains a live SSL connection to the IMAP server which fetches the login credentials from the `settings.ini` files. You can copy-paste these as-is in all filters.

```python
def filter(email) -> bool:
  return "invoice" in [email.body["text/plain"].lower(), email.header["Subject"].lower()]

def action(email):
  email.move("INBOX.Invoices")
```
are the filtering template function. As input argument, they take an `email` instance of the `EMail` instance as defined in `/src/mailserver.py`. The `filter` function performs the test over the email content and output a boolean, `True` if the conditions are met, `False` otherwise. If `True`, the `action` function is executed on the email, otherwise nothing happens. Here, the filter checks if the body or the subject of the email contain the word "invoice" and the action taken if that is verified is to move the email to the `Invoices` IMAP folder.

```python
mailserver.get_mailbox_emails("INBOX")
mailserver.filters(filter, action, filtername)
```
finally opens a mailbox, here set to "INBOX", and then passes on the `filter` and `action` methods to the mail loop. These will then be run sequentially on the `n` latests emails in "INBOX". By default, the number of emails loaded from the mailbox is set to whatever is set as `entries =` in `settings.ini` under the `imap` section.