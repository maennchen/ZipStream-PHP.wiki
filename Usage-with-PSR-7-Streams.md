## Description
PSR-7 streams are [standardized streams](https://www.php-fig.org/psr/psr-7/).

ZipStream-PHP supports working with these streams with the function `addFileFromPsr7Stream()`. This function takes 3 parameters:

* name: path of the file in archive (including directory)
* stream: this is a PSR-7 stream
* (optional) a FileOptions object:
     *  time     - Last-modified timestamp (seconds since the epoch) of this file.  Defaults to the current time.
     *  comment  - Comment related to this file.

## Example

~~~php
$stream = $response->getBody();
// add a file named 'streamfile.txt' from the content of the stream
$zip->addFileFromPsr7Stream('streamfile.txt', $stream);
~~~
