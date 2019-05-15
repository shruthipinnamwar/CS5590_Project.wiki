
# Project: Grocery List Scanner

<h4>Team Details
Lab Id: 10</h4>
<blockquote>
 <p><strong>Name: </strong> Shruthi Pinnamwar</p>
 <p><strong>Email Id: </strong>spdb6@mail.umkc.edu</p>
<p><strong>Class Id: </strong>21</p>
 </blockquote>
<blockquote>
 <p><strong>Name: </strong>Anusha Muppalla </p>
 <p><strong>Email Id: </strong>amfb7@mail.umkc.edu</p>
 <p><strong>Class Id: </strong>17</p>
</blockquote>
<blockquote>
 <p><strong>Name: </strong>Vidyullatha Lakshmi Kaza </p>
 <p><strong>Email Id: </strong>vkrwc@mail.umkc.edu</p>
<p><strong>Class Id: </strong>11</p>
 </blockquote>

# Objective:

Grocery List Scanner is an Android application used to scan the grocery items by using their barcodes and make a Grocery List for you to help shopping

# Technologies used:
### ANdroid, SQlite

# Source Code :
### [https://github.com/shruthipinnamwar/CS5590_Project](https://github.com/shruthipinnamwar/CS5590_Project)

### Libraries Used: ZXING Package

It is an opensource, multi-format 1D/2D barcode image processing library ported to typescript from java.
The library includes:
Scan QR code from image,
Scan QR code from video file,
Scan QR code from video camera,
Scan QR code from write QR code to SVG
For scanning and reading the QR Code we must include the “ZXING” library in the gradle file. In order to add this compiler dependency, we should add the following commands in build.gradle file to access all the methods and classes from the package.

![](https://github.com/shruthipinnamwar/CS5590_Project/blob/master/Documentation/ZXING.png)

## Main Activity

We have used relative layout and created buttons for scan and generator. Intent is used to navigate from home page to generator activity and scanner activity.

![](https://github.com/shruthipinnamwar/CS5590_Project/blob/master/Documentation/1.%20Main%20Activity.jpg)

## Generator Activity

Relative layout is used and button for generator. We have used created an object for multiformat writer to store the generated QR code from text, whereas bitmap is used to get access from camera using bit matrix in the form of barcode format as QR_CODE,200,200

![](https://github.com/shruthipinnamwar/CS5590_Project/blob/master/Documentation/2.%20Generator%20Activity.jpg)

## Scan Activity

We have used button for scan, when we click that it scans the barcode and stores the name of the product and stored in list. For this activity we have created integrator object and called the methods like setcameraid() for camera access,setprompt() for scanning, intiatescan () for enabling a scanning by a line and setbeepenabled(), setdesiredbarcodeformats() by parsing all QR code types into it.

![](https://github.com/shruthipinnamwar/CS5590_Project/blob/master/Documentation/3.%20Scan%20Activity.jpg)

## Grocery List Activity 

Used SQLite Database to save the Grocery List. Created a database instance, Created a Class for Lists. Added Setters and Getters for List class. Updated the list after the item's barcode is scanned. And added it to ListView to show the Grocery List in the Activity

![GroceryListActivity](https://github.com/shruthipinnamwar/CS5590_Project/blob/master/Documentation/GroceryListActivity.PNG)


## List Class
![https://github.com/shruthipinnamwar/CS5590_Project/blob/master/Documentation/ListClass.PNG](https://github.com/shruthipinnamwar/CS5590_Project/blob/master/Documentation/ListClass.PNG)### Grocery List Layout List

### Used ListView to show the Grocery List
![](https://github.com/shruthipinnamwar/CS5590_Project/blob/master/Documentation/GroceryListXML.PNG)

## Outputs

![](https://github.com/shruthipinnamwar/CS5590_Project/blob/master/Documentation/initial.PNG)

## **Generator Output**

![](https://github.com/shruthipinnamwar/CS5590_Project/blob/master/Documentation/GenerateQR2.PNG)

## **Scanner Outputs**

![](https://github.com/shruthipinnamwar/CS5590_Project/blob/master/Documentation/Screenshot-1.jpeg)

![](https://github.com/shruthipinnamwar/CS5590_Project/blob/master/Documentation/Screenshot-2.jpeg)

![](https://github.com/shruthipinnamwar/CS5590_Project/blob/master/Documentation/Screenshot-3.jpeg)

![](https://github.com/shruthipinnamwar/CS5590_Project/blob/master/Documentation/Screenshot-4.jpeg)

### Grocery List after Scanning

![](https://github.com/shruthipinnamwar/CS5590_Project/blob/master/Documentation/List.PNG)

## References:

http://www.kmvportal.co.in/Course/MAD/Android%20Book.pdf

https://developers.google.com/android/for-all/vocab-words/

https://developer.android.com/guide/topics/media/camera

https://developer.android.com/training/data-storage/sqlite.html

