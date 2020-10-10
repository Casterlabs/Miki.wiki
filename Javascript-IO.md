This is part of the Javascript Api documentation.

# `files`
#### Provides functions for writing and reading to the disk
<br>

***

### `files.get(file)`
_Gets the contents of a file as a string, throws an exception if an IO error occurs_

### `files.read(file)`
_Gets the contents of a file as a string, throws an exception if an IO error occurs_

### `files.exists(file)`
_Tests to see if a file exists, returns `true` or `false`, throws an exception if an IO error occurs_

### `files.create(file)`
_Creates the specified file, throws an exception if an IO error occurs_

### `files.write(file, content)`
_Writes the contents to a file as a string, throws an exception if an IO error occurs_

<br>
<br>
<br>
<br>
<br>

# `internet`
#### Provides functions for retrieving information from the web
<br>

***

### `internet.get(url)`
_Performs an HTTP get request and returns the string contents of the request_

### `internet.post(url, body)`
_Performs an HTTP post request using the specified body and returns the string contents of the request_

### `internet.method(url, method, body)`
_Performs an HTTP request using the specified method and body and returns the string contents of the request_
