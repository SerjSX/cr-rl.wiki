### Welcome to the cr-rl wiki! Here you will find the basics if you're interested in contributing this project (forking it and then sending a pull request).

***

First, you will go to the HTML file. 

***

#### Custom ROMs
On line 41 you can see this comment:
`<!--Custom ROMs Under Here-->`

Under that comment you will find the custom roms section until you see this comment:
`<!--Custom ROMs Section Over-->`

Right before the `<!--Custom ROMs Section Over-->` comment you can add custom roms with this template:<br>
`      <tr>`<br>
        `<td class="table-content table-content-first table-inputs" id="customrom_name"></td>`<br>
        `<td class="table-content table-content-middle table-inputs" id="customrom_rating"></td>`<br>
        `<td class="table-content table-content-last table-inputs">`<br>
        `<a target="_blank" id="customrom_website">Website</a>`<br>
        `<br> `<br>
        `<a target="_blank" id="customrom_devices">Devices List</a>`<br>
        `<br>`<br>
        `<a target="_blank" id="customrom_sourcecode">Source Code</a>`<br>
      `</td>`<br>
      `</tr>`<br>

There are several points to focus on this part, mainly they're ids:
* customrom_name/rating/website/devices/sourcecode: in this part, as you can see there are several ids that startwith "customrom". You will just replace the "customrom" with the custom ROM's name. Don't touch the other parts, it's that simple!

***

#### Custom Recoveries
On line 196 (or search) you can see this comment:
`<!--Custom Recoveries Under Here-->`

Under that comment you will find the custom recoveries section until you see this comment:
`<!--Custom Recoveries Section Over-->`

Right before the `<!--Custom Recoveries Section Over-->` comment you can add custom recoveries with this template:<br>
`      <tr>`<br>
        `<td class="table-content table-content-first table-inputs" id="customrecovery_name"></td>`<br>
        `<td class="table-content table-content-middle table-inputs" id="customrecovery_rating"></td>`<br>
        `<td class="table-content table-content-last table-inputs">`<br>
        `<a target="_blank" id="customrecovery_website">Website</a>`<br>
        `<br> `<br>
        `<a target="_blank" id="customrecovery_devices">Devices List</a>`<br>
        `<br>`<br>
        `<a target="_blank" id="customrecovery_sourcecode">Source Code</a>`<br>
      `</td>`<br>
      `</tr>`<br>

There are several points to focus on this part, mainly they're ids:
* customrecovery_name/rating/website/devices/sourcecode: in this part, as you can see there are several ids that startwith "customrecovery". You will just replace the "customrecovery" with the custom recovery's name. Don't touch the other parts, it's that simple!

***

