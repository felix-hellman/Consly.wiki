# WebCurl Wiki
Webcurl is a wrapper library designed to simplify communication with your C++ code and whatever web-api you would like to use in your application.
## Building and Linking
### Installation

Installation example for Ubuntu 17.10
Install build-essential substitute for your build, e.g. base-devel for arch.
Also install libcurl and python, where libcurl is a dependancy and python is used to generate testcases.
```bash
sudo apt install build-essential libcurl4-gnutls-dev python
git clone https://github.com/felix-hellman/Consly
cd Consly
make ; sudo make install
cd ..
rm -rf Consly
```
### Linking with your code
Example of linking
```bash
g++ -std=c++14 yourcode.cpp -o yourapp -lconsly -lcurl
```

## How to use

### Twitter Example

### Imgur Example, Posting Images
```cpp
#include <iostream>
#include <consly>

int main()
{
	Consly::WebCurl w;
	Consly::Request r1,r2;

	std::string auth = "authorization: Bearer " + accesstoken; //This is your api accesstoken
	std::string imageURL_1 = "http://www.publicdomainpictures.net/pictures/210000/velka/statue-of-liberty-1485195728rRZ.jpg";
	std::string imageURL_2 = "http://www.publicdomainpictures.net/pictures/40000/velka/raton-laveur-4.jpg";

	r1.addHeader(auth);
	r1.setURL("https://api.imgur.com/3/image");

	//We can use r1 as a template for r2
	r2 = r1;

	r1.addForm("image", imageURL_1);
	r1.addForm("description","Freedom!");

	r2.addForm("image", imageURL_2);
	r2.addForm("description","Racoon!");

	//We can also do multiple consecutive posts
	w.post(r1);
	w.post(r2);

	//And read the status later
	std::cout << r1.getBuffer() << std::endl;
	std::cout << r2.getBuffer() << std::endl;

	return 0;
}
```