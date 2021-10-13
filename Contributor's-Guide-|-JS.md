### Welcome to the cr-rl wiki! Here you will find the basics if you're interested in contributing this project (forking it and then sending a pull request).

***

First, you will go to the JS file according to the section.

***

#### Custom ROMs
Go to the "roms.js" file that's in the "javascript" folder.

At the bottom of the page add this:<br>
`const CustomROM = ["Custom ROM Name", Rating Number, "Website Link", "Devices Link", "Source Code Link"]`<br>
`document.getElementById("customrom_name").textContent = CustomROM[0];`<br>
`document.getElementById("customrom_rating").textContent = CustomROM[1];`<br>
`document.getElementById("customrom_website").setAttribute("href", CustomROM[2]);`<br>
`document.getElementById("customrom_devices").setAttribute("href", CustomROM[3]);`<br>
`document.getElementById("customrom_sourcecode").setAttribute("href", CustomROM[4]);`<br>

Here are the key points to know and replace:
* CustomROM: this is on the first line next to the "const". Replace this word with the custom ROM's name with full format but no spacing. As in if it's LineageOS you replace it with "LineageOS" (without the "").
* "Custom ROM Name": this is on the first line in the []. This is an item in an array in Javascript. Replace it with the custom ROMs name, spacing allowed. For example if it's LineageOS: "LineageOS" (with "" around it just like in the example).
* Rating Number: this is on the first line in the []. This is an item in an array in Javascript. Replace it with the custom ROMs rating, spacing not allowed. For example if it's 8: 8 (without "" around it just like in the example, it's not necessary with numbers).
* "Website Link": this is on the first line in the []. This is an item in an array in Javascript. Replace it with the custom ROMs website link, spacing not allowed. 
* "Devices Link": this is on the first line in the []. This is an item in an array in Javascript. Replace it with the custom ROMs Devices section on their website, spacing not allowed. For example if it's LineageOS: "https://wiki.lineageos.org/devices/" (with "" around it just like in the example).
* "Source Code Link": this is on the first line in the []. This is an item in an array in Javascript. Replace it with the custom ROMs source code link (Github, Gitlab...), spacing not allowed.
* customrom_name/rating/website/devices/sourcecode: in this part, as you can see there are several ids that startwith "customrom". You will just replace the "customrom" with the custom ROM's name (the same as you put in the HTML file!).
* CustomROM[0]/[1]/[2]/[3]/[4]: these identify the arrays in the variable CustomROM from the first point. [0] is the first object in the array (the name of the custom rom), [1] is the second object in the array (the rating of the custom rom), [2] is the third object in the array (the website link of the custom rom), [3] is the fourth object in the array (the devices list link of the custom rom) and the [4] is the fifth object in the array (the source code link of the custom rom).

That's all you need to know! Look at the ones already added to know how it works.

***

#### Custom Recoveries
Go to the "recoveries.js" file that's in the "javascript" folder.

At the bottom of the page add this:<br>
`const CustomRecovery = ["Custom Recovery Name", Rating Number, "Website Link", "Devices Link", "Source Code Link"]`<br>
`document.getElementById("customrecovery_name").textContent = CustomRecovery[0];`<br>
`document.getElementById("customrecovery_rating").textContent = CustomRecovery[1];`<br>
`document.getElementById("customrecovery_website").setAttribute("href", CustomRecovery[2]);`<br>
`document.getElementById("customrecovery_devices").setAttribute("href", CustomRecovery[3]);`<br>
`document.getElementById("customrecovery_sourcecode").setAttribute("href", CustomRecovery[4]);`<br>

Here are the key points to know and replace:
* CustomRecovery: this is on the first line next to the "const". Replace this word with the custom recovery's name with full format but no spacing. As in if it's TWRP you replace it with "TWRP" (without the "").
* "Custom Recovery Name": this is on the first line in the []. This is an item in an array in Javascript. Replace it with the custom recovery's name, spacing allowed. For example if it's TWRP: "TWRP" (with "" around it just like in the example).
* Rating Number: this is on the first line in the []. This is an item in an array in Javascript. Replace it with the custom recovery's rating, spacing not allowed. For example if it's 8: 8 (without "" around it just like in the example, it's not necessary with numbers).
* "Website Link": this is on the first line in the []. This is an item in an array in Javascript. Replace it with the custom recovery's website link, spacing not allowed. 
* "Devices Link": this is on the first line in the []. This is an item in an array in Javascript. Replace it with the custom recovery's Devices section on their website, spacing not allowed. For example if it's TWRP: "http://twrp.me/" (with "" around it just like in the example).
* "Source Code Link": this is on the first line in the []. This is an item in an array in Javascript. Replace it with the custom recovery's source code link (Github, Gitlab...), spacing not allowed.
* customrecovery_name/rating/website/devices/sourcecode: in this part, as you can see there are several ids that startwith "customrecovery". You will just replace the "customrecovery" with the custom recovery's name (the same as you put in the HTML file!).
* CustomRecovery[0]/[1]/[2]/[3]/[4]: these identify the arrays in the variable CustomRecovery from the first point. [0] is the first object in the array (the name of the custom recovery), [1] is the second object in the array (the rating of the custom recovery), [2] is the third object in the array (the website link of the custom recovery), [3] is the fourth object in the array (the devices list link of the custom recovery) and the [4] is the fifth object in the array (the source code link of the custom recovery).

That's all you need to know! Look at the ones already added to know more how it works.