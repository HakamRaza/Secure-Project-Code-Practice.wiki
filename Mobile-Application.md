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
3. Validate to accept letters, numbers, dashes and underscores and not space (alpha_dash)
4. Validate type is string

Sample Regex:
* "^[\w-]*$"
* [Test Username Regex Here](https://regex101.com/r/1FKJJy/1)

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


### Number Input
1. Validate input within reasonable range
> Percentage: `1-100` (range 1 -100)

> Postcode: `10000 - 99999` (fixed 5 round numbers)

> Price: `0.01 - 999999.99` ( range 0 - 999999 round numbers and 2 decimals)

> Latitude: `2.000000 - 4.000000` ( range 2-4 with max 6 decimals accuracy)

> Longitude: `100.000000 - 107.000000` ( range 100-107 with max 6 decimals accuracy)

2. Trim input
3. Validate only numeric type
4. Validate format if within acceptable decimals or round number

Sample Regex:
https://stackoverflow.com/questions/2811031/decimal-or-numeric-values-in-regular-expression-validation/39399503#39399503

### Date Input
1. Validate input within reasonable dateframe (min and max)
2. Trim input
3. Validate only number and dash
4. Validate format date YYYY-mm-dd to server
5. End date is after or the same to the date of start. 
> Eg: `startDate: 2021-10-09 , endDate: 2021-10-10`

Sample Regex:
* ""
* 

### Time Input
1. Validate input within reasonable timeframe
2. Trim input
3. Validate only number and ":"
4. Validate format time H:i:s in 24Hours format to Server
5. End time is after to the time of start. 
> Eg: `startTime: 10:30:00 , endTime: 11:00:00`

Sample Regex:
* ""
* 

### Address Input
1. Validate input separately the address, city and state
2. Sanitize, canonicalize and trim input
3. Validate address to contain alphanumeric dash with max char 225
4. Validate city and state only contain letters and space with max char 30
5. Recommended using picker for city and state with predetermined input
6. Validate all type are string

Sample Regex:
* ""
* 


### Email Input
1. Validate length is min 8 char
2. Sanitize, canonicalize and trim input
3. Validate to contain alphanumeric characters
4. Validate type is string converted in lower case

Sample Regex:
* "/^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/"
* [Test Email Regex Here](https://regex101.com/r/cbMyzj/1)


## File Upload Validation
1. Create a array string of file extension whitelist
2. Validate extension (less secure!)
3. Validate max file size

Example JS:
`const fileExtArr = ["png", "jpeg", "tft", "bmp", "jpg"];
const maxFileSize = 4194587;
`

`function validateUploadedFile(elementId) {
	let fileElement = getElement(elementId);
	const ext = fileUploadJson.docType || "";
	if (ext == "" || fileExtArr.indexOf(ext.toLowerCase()) < 0) {
		fileElement.parentElement.parentElement.nextElementSibling.innerHTML = "Please select a file type (PNG, JPEG, TFT, BPM, JPG, PDF)";
		disableLoader();
		return false;
	} else if (parseInt(fileElement.getAttribute('fs')) > maxFileSize) {
		fileElement.parentElement.parentElement.nextElementSibling.innerHTML = "File size exceeds 4MB. Kindly select a different file";
		disableLoader();
		return false;
	}
	return true;
}
`

