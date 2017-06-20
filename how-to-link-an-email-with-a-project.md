# reason
By linking an email-address to a project you are able to send a mail to that project and an issue is created.

## edit which file
By editing the file receive_imap.sh.
credentials are in the file .env in the same directory

## default setup in receive_imap.sh
* port 993
* host is set in .env
* username is set in .env
* password is set in .env
* project=myproject (For testing purposes: you must create this project in Redmine)
* Tracker=Support (only issues of type 'Support' is created)