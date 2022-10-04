**Virtual Secretary** is designed to require as little programming as possible while still retaining the full potential of Python should you need it. The configuration is done by using declarative `settings.ini` files and templated Python filters. 

An example configuration is provided in the repository in the `examples` folder, you can copy it somewhere and start editing it.

*Note : only the IMAP emails connectors are implemented for now*.

## Configuration structure

### Folders tree

Let's say your configuration base folder is called `config` for simplicity. It should contain at least a subfolder `common`, for global filters, and an email subfolder that you can call whatever you want. You may add as many subfolders as you want and name them as you want, only the `common` on is mandatory and subfolders will be processed in alphabetical order.

Each subfolder (except `common`) should contain a `settings.ini` file containing the credentials (server, login, password) for all your IMAP, SMTP, CardDAV, CalDAV and MySQL accounts. Each folder can be set for at most one account for each protocol, if you need to configure a "one to many" or a "many to one" kind of situation, you have to manage each input -> output combination in a separate subfolder. `settings.ini` files should look like that : 

```ini
[imap]
user = me@server.com
password = XXXXXXXX
server = mail.server.com
entries = 20
```

### Filter naming convention

The subfolders contain the filters, which are Python files with `.py` extension. The names of the filter files contain processing instructions given to the main program, therefore they need to follow a specified format.

There are 2 kinds of filters:

1. Typical filters, performing read-write operations in real-time, which filenames are prefixed with 2 digits declaring their execution priority (`00` runs first, `99` runs last),
2. Learning filters, performing read-only operation that can be deferred at convenient times, which filenames are prefixed with `LEARN`. They don't get priorities.

The typical filters are run by calling `$ python src/main.py config process` and the learning filters are run `$ python src/main.py config learn`. This gives you the opportunity to run heavy data parsing operation at times where your mailbox is not busy, without destroying real-time responsivity. Learning filters have no explicit priorities, they will be processed by alphabetical order. Note that nothing prevents you from using learning filters as processing filters, and the other way around, they ultimately run the same — it's up to you to follow the scripting hygiene you find suitable and to apply some discipline. *I suggest respecting the intended use*.

After the prefix comes, separated by a dash `-`, comes the name of the trigger protocol (`imap`, `carddav`, `caldav`). The trigger is the kind of data that will start the filtering process, for example the `imap` protocol will loop the filters over emails, `carddav` will loop the filters over vCard contacts, etc.

Finally, the mnemonic name of the filter, separated again by a dash `-` from the previous. This is some meaningful name that will help you sort your filters for admin purposes. They accept letters (upper and lower case), digits, dashes and underscores.


### Summary 

That should leave you with something like : 

* `/config/`:
  * `/common/`:
    * `00-imap-spam.py`
    * `01-imap-urgent.py`
    * `LEARN-imap-ban-ip.py`
  * `/me/`:
    * `settings.ini`
    * `03-imap-family.py`
    * `04-imap-banks.px`
  * `/pro/`:
    * `settings.ini`
    * `03-imap-colleagues.py`
    * `04-imap-clients.py`

## Email filters 

### Structure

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
finally opens a mailbox, here set to "INBOX", and then passes on the `filter` and `action` methods to the mail loop. These will then be run sequentially on the `n` latests emails in "INBOX". By default, the number of emails loaded from the mailbox is set to whatever is set as `entries =` in `settings.ini` under the `imap` section. It is possible to override the global setting by calling `mailserver.get_mailbox_emails("INBOX", n_messages=20)`. 

The line `mailserver.filters(filter, action, filtername)` can be called as-is and will apply the filters only once by email, meaning if you execute the main script more than once, emails already processed will be ignored. This is done by keeping a database of already-processed emails in an hidden file, identifying emails by an unique MD5 hash and timestamp, and recording the number of runs for each filter. This is especially useful to manually take over auto spam filters : auto filters run just once, giving the user the opportunity to correct, but don't re-apply on top of user changes. To bypass this limit, you can call `mailserver.filters(filter, action, filtername, runs=-1)` or set `runs =` to the max number of runs you want.

It is possible to call the filters on more than one mailbox in the same filter file, like : 
```python
mailserver.get_mailbox_emails("INBOX")
mailserver.filters(filter, action, filtername)

mailserver.get_mailbox_emails("INBOX.spam")
mailserver.filters(filter, action, filtername)
```

### Filtering fields

The `/src/mailserver.py` script decodes and parses emails content, and provides direct access to the different fields through the `EMail` class. Here are the available fields that you can query to write your filters:

* `Email.headers` is a dictionary containing the header fields found in the email : 
  * Mandatory fields : 
     * `EMail.headers["From"]` : sender of the email, either an single email like `j.doe@server.com` or a name/email pair like `John Doe <j.doe@server.com>`. For convenience, the email address is parsed and provided alone in the property `EMail.sender_email` as `j.doe@server.com` no matter how it is declared in `EMail.headers["From"]`,
     * `EMail.headers["Date"]` : date of sending of the email,
     * `EMail.headers["Subject"]` : subject of the email, may be set to empty string,
     * `EMail.headers["To"]` : recipient of the email, mandatory but mildly irrelevant here,
     * `EMail.headers["Message-ID"]` : an unique ID set by the SMTP server that sent the email. It should be defined but some spam emails don't have one. 
  * Optional fields : 
     * `EMail.headers["Return-Path"]` : usually used by newsletters and auto mailing, it sets the email address to notify when an email bounces (can't be delivered). Mailing-lists software can then run scripts that fetch bounces from the email capturing them and remove the bouncing address from their lists.
     * `EMail.headers["Reply-To"]` : the preferred email address to be used if you intend on replying to this email (typically the same as the one which sent it, but not necessarily),
     * `EMail.headers["Delivery-date"], `EMail.headers["Envelope-to"]`
  * Mass-mailing (newsletters or spam) fields : 
     * `EMail.headers["Precedence"]` : set to `bulk` if the email was sent through a mass-mailing system, good hint to detect newsletters,
     * `EMail.headers["List-Unsubscribe"]` : for bulk emails, this must to be set to either an unique link to follow to unsubscribe from the mailing list, or an email address to which send some email to opt-out the mailing list. Many spam emails don't define it, which is a good clue.
     * `EMail.headers["List-Unsubscribe-Post"]` : defines the method to unsubscribe from the mailing list. Should be set to `List-Unsubscribe=One-Click`, which means you only need to visit the URL set in `EMail.headers["List-Unsubscribe"]` to get removed from the mailing list. Unfortunately, most spammers use a double opt-out technique where you need to visit the link AND click on a confirmation button, which means you can't script a mass-unsubscribe filter.
     * `EMail.headers["List-ID"]`, `EMail.headers["Feedback-ID"]`,
   * Non-standard fields : 
      * `EMail.headers["X-Mailer"] : user agent sending the email,
      * `EMail.headers["X-Spam-Status"]`, `EMail.headers["X-Spam-Score"]`, `EMail.headers["X-Spam-Bar"]`, `EMail.headers["X-Ham-Report"]`, `EMail.headers["X-Spam-Flag"]` : SpamAssassin headers. 
* `EMail.body` is a dictionary containing the body of the email : 
  * `EMail.body["text/html"]` contains the HTML version of the email if any. If there is none, the plain text version is copied in there.
  * `EMail.body["text/plain"]` contains the plain text version of the email if any. If there is none, the HTML version is parsed to remove markup, images and styles then used as the plain text version.
* `EMail.flags` is a flat string of characters containing all the IMAP flags, standard and user-defined, like `\Seen` if the message has been read or `Junk` if Thunderbird detected it as spam, or any custom flag you set.
* `EMail.ip` is a list of all the IP of the servers through which your email transited before getting into your mailbox. It is parsed from the whole email content but IP are mostly recorded in the `Received` header.
* `EMail.url` is a list of tuples containing all URLs in the email body, both from the plain text and HTML versions. The tuples split URLs as `(domain, page)` like : 
   * `https://google.com/index.php` is broken into `('google.com', '/index.php')`
   * `https://google.com/` is broken into `('google.com', '/')`
   * `https://google.com/login.php?id=xxx` is broken into `('google.com', '/login.php')` 
* `EMail.uid` is the unique ID set by the IMAP server. There is a caveat though : it is relative to a particular mailbox and doesn't follow emails through mailboxes, meaning if you move an email in another folder, this UID will change. Since this is very annoying, the `Email` class provides another unique ID :
* `EMail.hash` is a truly unique ID for each email which addresses the problems of the UID above, generated from the Unix timestamp of the sending date and the MD5 hash of the `Received` header. Since the `Received` header contains the network route followed by the email between sender and recipient (including domains, IPs and times), it is pretty much unique to each email. The Unix timestamp is added for legibility, so sorting hashes alphabetically will also sort chronologically. This hash is used in the filter databases to record the number of runs of each email and will (should ?) survive moving operations between folders and even mailboxes, but the IMAP server knows nothing about it.
* `EMail.attachments` is a list of the file names of all the attachments. It does not contain the actual files, but allows to detect the files extension.
* Regular expressions : 
  * `EMail.url_pattern` is the regex used to extract URLs from the body,
  * `EMail.email_pattern` is the regex used to extract the email from the `From` header.
  * In your filters, to extract all emails from the body, you could then reuse them like `EMail.email_pattern.findall(EMail.email.body["text/html"])`.
* Tests and checks : those are helper functions but essentially just check the content of `EMail.flags` (see below in the actions),
  * `EMail.is_read() -> bool` : check if the email has the standard tag `\Seen` which means it has been read,
  * `EMail.is_recent() -> bool` : check if the email has the standard tag `\Recent` which means no other email client got it yet,
  * `EMail.is_draft() -> bool` : check if the email has the standard tag `\Draft` which means the email has been written but not sent yet,
  * `EMail.is_answered() -> bool` : check if the email has the standard tag `\Answered` which means you sent a reply to it,
  * `EMail.is_important() -> bool` : check if the email has the standard tag `\Flagged` which means it has been labelled as important.
* Default IMAP folders, auto-detected from the IMAP server : 
  * `EMail.mailserver.junk` : IMAP path of the default spam/junk folder, typically like `INBOX.spam`,
  * `EMail.mailserver.trash` : IMAP path of the default trash bin folder, typically like `INBOX.trash`,
  * `EMail.mailserver.archive` : IMAP path of the default archive folder, typically like `INBOX.archive`,
  * `EMail.mailserver.sent` : IMAP path of the default sent emails folder, typically like `INBOX.sent`.

### Email actions

The `EMail` class references the `MailServer` instance containing the active IMAP connection in `EMail.mailserver`. The `MailServer` class is inherited from the `imaplib.IMAP4_SSL` class that comes with the standard Python module `imaplib`. This can be used to call directly the underlying `imaplib` methods from the `Email` instance and therefore from your filters. But the `EMail` class provides proxy methods and implements various usual actions so you can reuse them efficiently in your filter code : 

* `print(EMail)` will print a condensed version of the email, including subject, date, sender, flags, UID, etc. Useful for debugging.
* Tagging :
  * `EMail.tag(keyword:str)` : allows to add any tag (also named keyword or flag or label) to your emails. Note that Thunderbird has a quirk here : any tag you add programmatically here will need to be added also in Thunderbird GUI in order to appear in Thunderbird. NextCloud Mail (and apparently Horde, which provides the base libs for NextCloud Mail) detects them automatically and shows them without any fuss. 
  * `EMail.untag(keyword:str)` : allows to remove any tag from your emails.
  * `EMail.mark_as_important(mode:str)` : add or remove the `\Flagged` standard flag which is interpreted by most clients as an "important" label. The `mode` needs be set to `"add"` or `"remove"`. It is an alias of `EMail.tag("\\Flagged")` and `EMail.untag("\\Flagged")`.
  * `EMail.mark_as_read(mode:str)` : add or remove the `\Seen` standard flag which is interpreted by clients as "read". The `mode` is set as the previous. It is also an alias of `EMail.tag` and `EMail.untag`.
  * `EMail.mark_as_answered(mode:str)` : add or remove the `\Answered` standard flag. The `mode` is set as the previous. It is again an alias of `EMail.tag` and `EMail.untag`.
* Moving : `EMail.move(folder:str)` : move the email to the specified folder, like `INBOX`. If the folder does not exist, it will be automatically created. Note that folder names are case-sensitive. To see what folders are available in your mail account, look at the first lines of the `sync.log` in your email subfolder : they will be listed.
* Deleting : `EMail.delete()` : entirely removes an email from your mailbox. This is without recuperation and will not use the trash bin. If you want to use the trash been, you need to move the email to trash, for example with `EMail.move("INBOX.trash")`.
* Mark as spam : `EMail.spam(spam_folder="INBOX.spam")` : add the `Junk` flag to the email (like Thunderbird) and move the email to the spam folder. Check that it's the right folder for your mail server.

## Testing and debugging filters

When your filters and configuration files are written, you can start the main script with the path to the config file as an argument:
```bash
$ python src/main.py /path/to/config process
```

This results in something like:
```bash
$ python src/main.py config/ process

Executing filter 00-imap-spam.py :
  - IMAP        took 6.689 s    to query        50 emails from INBOX
  - Parsing     took 0.536 s    to parse        50 emails
  - Filtering   took 0.041 s    to filter       50 emails

Executing filter 01-imap-newsletters.py :
  - IMAP        took 5.826 s    to query        50 emails from INBOX
  - Parsing     took 0.522 s    to parse        50 emails
  - Filtering   took 0.042 s    to filter       50 emails

Executing filter 06-imap-calendar-rsvp.py :
  - IMAP        took 5.972 s    to query        50 emails from INBOX
  - Parsing     took 0.619 s    to parse        50 emails
  - Filtering   took 0.044 s    to filter       50 emails

Global execution took 27.59 s. Mind this if you use cron jobs.
```

In each subfolder, a `sync.log` plain-text file will keep track of every successful action made on emails. The output of the terminal, when you run the main script, will output all errors and exceptions met during the execution of the program, as well as a log of filters run and runtimes.

The history database of all filters is stored as an hidden file along with their filter. Say you run a filter which name is `00-imap-spam.py`, its database is stored in the same subfolder and named `.00-imap-spam.py.log`. In case of a problem, you can safely remove this file but this will then re-run the filter for all emails so beware of the consequences if your filters are run more than once (or any specified number of times). Those logs are not plain-text but Python dictionaries saved as pickle format (binary dump of the memory). This makes them impossible to read outside Python but very efficient to read/write and reasonably small.