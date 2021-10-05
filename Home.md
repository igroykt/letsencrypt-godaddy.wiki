# LetsEncrypt GoDaddy Wiki

## Unix

### Configuration
**[GENERAL]**

| Function      | Description                                                            | Default value                            |
|---------------|------------------------------------------------------------------------|------------------------------------------|
| ZONE          | Domains list (comma separated            )                             | None                                     |
| ADMIN_EMAIL   | certbot administrator E-mail                                           | None                                     |
| DNS_SERVER    | DNS servers list (comma separated)                                     | 8.8.8.8                                  |
| TTL           | TTL of TXT records                                                     | 600                                      |
| SLEEP         | Wait for DNS zones update (in seconds)                                 | 120                                      |
| LE_CONFIG_DIR | Path to store configurations and certificates                          | c:\\\\letsencrypt                        |
| CERTBOT       | Path to certbot                                                        | c:\\\\certbot\\\\bin\\\\certbot.exe      |
| LE_LOG        | Path to certbot log                                                    | c:\\\\certbot\\\\log\\\\letsencrypt.log  |

LE_CONFIG_DIR useful when you need http challenge for some resources. In that case for dns challenge you can specify path like /etc/letsencrypt-dns.

TTL default value is 600. This is minimal value that can be set.

**[WEBSERVER]**

| Function      | Description                                   | Default value             |
|---------------|-----------------------------------------------|---------------------------|
| ENABLED       | Activation flag                               | false                     |
| TEST_CONFIG   | Command for web-server configuration test     | /usr/sbin/nginx -t        |
| RELOAD_CONFIG | Command to reload web-server                  | /usr/sbin/nginx -s reload |

**[SMTP]**

| Function | Description                      | Default value |
|----------|----------------------------------|---------------|
| ENABLED  | Activation flag                  | false         |
| SERVER   | Server address                   | 127.0.0.1     |
| PORT     | Server port                      | 25            |
| USERNAME | Username                         | None          |
| PASSWORD | Password                         | None          |
| FROM     | Outgoing mail address            | None          |
| TO       | Recipient (comma separated)      | None          |

If MTA has no authentication, then leave USERNAME and PASSWORD empty.

**[SLACK]**

| Function | Description                   | Default value |
|----------|-------------------------------|---------------|
| ENABLED  | Activation flag               | false         |
| WEBHOOK  | Incoming webhook              | None          |

Find WEBHOOK at [bot registration page](https://api.slack.com/apps) in Features -> Incoming webhooks.

**[TELEGRAM]**

| Function | Description                   | Default value |
|----------|-------------------------------|---------------|
| ENABLED  | Activation flag               | false         |
| TOKEN    | Bot token                     | None          |
| CHAT_ID  | Chat identificator            | None          |

In order to find CHAT_ID send GET request https://api.telegram.org/botXXX:YYYY/getUpdates, where XXX:YYYY it's a bot token. In order to find CHAT_ID of group you should add bot into group and send message /my_id @mybotname.

**[POSTHOOK]**

| Function | Description                  | Default value |
|----------|------------------------------|---------------|
| ENABLED  | Activation flag              | false         |
| SCRIPT   | Path to script               | None          |

POSTHOOK let you run your script. It might be useful, when you need to sync certificates with other servers.

**[LOG]**

| Function | Description                   | Default value |
|----------|-------------------------------|---------------|
| LOG_FILE | Log file                      | main.log      |

LOG_FILE location directory is a directory where located "main". So you need to specify only log filename.

## Windows

### Configuration
**[GENERAL]**

| Function      | Description                                                            | Default value                            |
|---------------|------------------------------------------------------------------------|------------------------------------------|
| ZONE          | Domains list (comma separated            )                             | None                                     |
| ADMIN_EMAIL   | certbot administrator E-mail                                           | None                                     |
| DNS_SERVER    | DNS servers list (comma separated)                                     | 8.8.8.8                                  |
| TTL           | TTL of TXT records                                                     | 600                                      |
| SLEEP         | Wait for DNS zones update (in seconds)                                 | 120                                      |
| LE_CONFIG_DIR | Path to store configurations and certificates                          | c:\\\\letsencrypt                        |
| CERTBOT       | Path to certbot                                                        | c:\\\\certbot\\\\bin\\\\certbot.exe      |
| LE_LOG        | Path to certbot log                                                    | c:\\\\certbot\\\\log\\\\letsencrypt.log  |

**[WEBSERVER]**

| Function      | Description                                   | Default value                          |
|---------------|-----------------------------------------------|----------------------------------------|
| ENABLED       | Activation flag                               | false                                  |
| TEST_CONFIG   | Command for web-server configuration test     | c:\\\\nginx\\\\sbin\\\\nginx -t        |
| RELOAD_CONFIG | Command to reload web-server                  | c:\\\\nginx\\\\sbin\\\\nginx -s reload |

## Arguments

| Key | Description                                  |
|-----|----------------------------------------------|
| -h  | Help                                         |
| -v  | Verbose                                      |
| -t  | Dry-run                                      |
| -n  | Obtain new certificate                       |
| -a  | Add/replace authentication data              |

By default application renew certificates. So for the first time you should run application with argument "-n".