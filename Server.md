## Configuration

### Anonymizing Server Detail
1. 


### Storing Keys & Secrets
1. Store all tokens, passwords or keys in an env file
2. Include the env file in gitignore
3.

### Fetching Keys & Secrets
1. All keys & secrets must be fetch not directly from .env rather by abstract layer of config.

Example Laravel:
> - Add key to .env `MAIL_API_KEY = FAKE1234qwert12345qwert1234qwert@#$%^KEY`
> - Add relation at config > services.php 
> `'mailer' => ['key' => env('MAIL_API_KEY')],`
> - Fetch key inside method using
> `$keyMail = config('services.mailer.key');`

### Securing Logs
1. 
2. 

### Directory Permissions


### Network Policies



## Handling Requests
### Rate Limiting

### Traffic Encryption

### Request Input Sanitization

### Request Input Validation

### Semantic Data Checks


## Handling Response
### Unspecific Response

