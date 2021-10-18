## Configuration

### Anonymizing Server Detail
1. 


### Storing Keys & Secrets
1. Store all tokens, passwords or keys in an env file
2. Include the env file in gitignore
3.

### Fetching Keys & Secrets
1. All keys & secrets must be fetch not directly from .env rather by abstract layer of config.

Example Laravel Framework:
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
1. Check the data request belong to the requester.

Example Laravel Framework:
> a. Implementation of policy for controller or

> `public function update(User $user, Relation $relation){
>     return $user->relation_id === $relation->user_id;
> }`

> b. Query the data belong to the user and then update if found

> `$hello = Hello::where("user_id", Auth::user()->id)->first();`

> `if($hello->isNotEmpty){
>    $hello->update(['whatever' => $request->whatever]);
> }`


## Handling Response
### Unspecific Response
1. Generalize response not specific to the source of error. Example:
> Instead of `Wrong password input`, use `The username or password did not match.`

2. Do not confirmed the credibility of input. Example:
> Instead of `Recovery email has been successfully sent to john@doe.com`, use `Check the inbox for the recovery email.`