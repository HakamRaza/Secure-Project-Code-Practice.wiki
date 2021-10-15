## Input Validation

### Name Input
1. Validate length is min 5 char and max 100 char
2. Sanitize, canonicalize and trim input
3. Validate to contain letters, space and @ only
4. Validate type is string

Sample Regex:
* "/^[a-z ,.`'´@-]+$/i"
* [Test Name Regex Here](https://regex101.com/r/wj6uXC/1)

### Username Input
1. Validate length is min 5 char and max 30 char
2. Sanitize, canonicalize and trim input
3. Validate to contain alphanumeric dash
4. Validate type is string

Sample Regex:


### Password Input
1. Validate length is min 8 characters
2. Sanitize, canonicalize and trim input
3. Validate to contain capital case, number, and special character
4. Validate type is string

Sample Regex:
* "/^(?=.*?[A-Z])(?=.*?[a-z])(?=.*?[0-9])(?=.*?[#?!@()$%^&*=_{}[\]:;\"'|\\<>,.\/~`±§+-]).{8,30}$/"
* [Test Password Regex Here](https://regex101.com/r/164pzw/1)

### Mobile Number Input
1. Validate input length is min 10 and max 12 digits
2. Sanitize, canonicalize and trim input
3. Validate only numbers with no dash, no +6 country code
4. Validate it start with 01* where * must not be 5.

Sample Regex:
* "/^01[0,1,2,3,4,6,7,8,9]\d{7,8}$/"
* [Test Mobile Regex Here](https://regex101.com/r/AtoQ20/1)


