# Calling Remote URL from C Program
By ~~admin~~ | May 14, 2010 | C Tutorials

*http://www.hiteshagrawal.com/c-tutorials/calling-remote-url-from-c-program/*

C language does not have in-built classes or methods to call remote HTTP URL. To achieve this we have to use third party libraries and in our case we will be using CURL libraries. In this article we will learn on how we can call remote HTTP URL from our C or C++ applications on linux systems.

## Download and Installing CURL:
Before downloading the CURL we will verify whether CURL is already installed or not. To verify the same two shared libraries will get installed inside `/usr/bin/` folders. These libraries are `curl` and `curl-config`. Try executing both these library you will get USAGE or manual message coming up.

In case if you are unable to find the curl shared libraries than curl can be downloaded from Download CURL. After downloading install the application using standard linux installation steps as listed below.

C
```
./configure
make
make install
```

## Checking whether CURL is installed or not:

C
```
[hitesh@Hitesh ~]$ curl
curl: try 'curl --help' or 'curl --manual' for more information
[hitesh@Hitesh ~]$
[hitesh@Hitesh ~]$ curl-config
Usage: curl-config [OPTION]

Available values for OPTION include:

  --ca        ca bundle install path
  --cc        compiler
  --cflags    pre-processor and compiler flags
  --checkfor [version] check for (lib)curl of the specified version
  --features  newline separated list of enabled features
  --help      display this help and exit
  --libs      library linking information
  --prefix    curl install prefix
  --protocols newline separated list of enabled protocols
  --version   output version information
  --vernum    output the version information as a number (hexadecimal)
[hitesh@Hitesh ~]$
```

## C/C++ Source Code Example:

C
```
#include <curl /curl.h>

void main() {
	long http_code = 0;
	CURL *curl;
  	CURLcode res;

	//Initializing the CURL module
	curl = curl_easy_init();

	if(curl) {

		// Tell libcurl the URL
		curl_easy_setopt(curl,CURLOPT_URL, "http://www.google.com");
		//curl_easy_setopt(curl, CURLOPT_POSTFIELDS, "data=114");

		res = curl_easy_perform(curl);

		if(CURLE_OK == res) {
		    curl_easy_getinfo(curl, CURLINFO_RESPONSE_CODE, &http_code);

		    if(http_code == 200) {
		        puts("Received 200 status code");
		    } else {
		        puts("Did not received 200 status code");
		    }
		}
	} else {
	    puts("Could not initialize curl");
	}
}
</curl>
```

## Compiling C Code
The syntax for compiling the C program using gcc is: `gcc [Shared Library] [C Program file] -o [Output File]`

If you don't specify the `-o` output file than it will create an .out file which will have the output of the c program. We can see the output by executing the file from console.

C
```
[hitesh@Hitesh ~]$ gcc -lcurl  test.c -o test
```
This will create an test file in same location from where you have executed the code. Now we have to execute the test file from console by calling

C
```
[hitesh@Hitesh ~]$ ./test
```

So from above if the curl is bale to access google.com than it will print `"Received 200 status code"`.


### 2 Responses to Calling Remote URL from C Program
---
**Sunil says:**  
*April 10, 2012 at 7:41 am*

When i execute this program am getting this error Can anyone help me?

```
prog1_curl.c:1:24: error: curl /curl.h: No such file or directory
prog1_curl.c: In function 'main':
prog1_curl.c:5: error: 'CURL' undeclared (first use in this function)
prog1_curl.c:5: error: (Each undeclared identifier is reported only once
prog1_curl.c:5: error: for each function it appears in.)
prog1_curl.c:5: error: 'curl' undeclared (first use in this function)
prog1_curl.c:6: error: 'CURLcode' undeclared (first use in this function)
prog1_curl.c:6: error: expected ';' before 'res'
prog1_curl.c:14: error: 'CURLOPT_URL' undeclared (first use in this function)
prog1_curl.c:17: error: 'res' undeclared (first use in this function)
prog1_curl.c:19: error: 'CURLE_OK' undeclared (first use in this function)
prog1_curl.c:20: error: 'CURLINFO_RESPONSE_CODE' undeclared (first use in this function)
prog1_curl.c: At top level:
prog1_curl.c:32: error: expected identifier or '(' before '<' token
```

---
**Erik says:**  
*December 11, 2012 at 12:49 pm*

I know this is old, but I was having the same issue and you need to install the curl-dev package (on Debian, anyway)

```
apt-get install libghc6-curl-dev
```
---
Techie Zone | Powered by Mantra & WordPress.