All Game Guide tables require a little styling done in the source code. 

Working Demo: https://codepen.io/Yisela/pen/oJEbBQ


***


Old version, **Table**:

![](https://i.imgur.com/CJt0OrK.png)

New version:

![](https://i.imgur.com/Z3ja7RZ.png)


***

Old version, **Legend**:

![](https://i.imgur.com/VLQ8Ska.png)

After:

![](https://i.imgur.com/mt0UY3M.png)


***

USAGE

The styles are applied to the Table and to its TDs.

**TABLE CONTAINER**

A new wrapping element is required to make the table scrollable for Mobile. This wrapping element should be used for ALL tables.
`<div class= "table-container">`

**TABLE**

Where it was:
`<table>`

Is now:
`<table border="1" class="tier-table">`

**TD**

Where it was:
`<td><font color="red"><b>Unplayable</b></font></td>`

Is now:
`<td class="unplayable">Unplayable</td>`

The classes that can be used are:

`.unplayable`
`.borderline`
`.playable`
`.smooth`
`.verysmooth`
`.silkysmooth`

The same applies to the **legend**.

Where it was:
`<table>`

Is now:
`<table border="1" class="tier-legend">`




***

## CODE

`<div class="table-container">`
   `<table border="1" class="tier-table">`
	`<tbody>`
		`<tr>`
			`<td width="20%"><b>Tier</b></td>`
			`<td width="20%"><b>1600x900</b></td>`
			`<td width="20%"><b>1920x1080</b></td>`
			`<td width="20%"><b>2560x1440</b></td>`
			`<td width="20%"><b>3840x2160</b></td>`
		`</tr>`
		`<tr>`
			`<td><a href="http://www.logicalincrements.com/" target="_blank">Destitute</a> (75)</td>`
			`<td class="unplayable">Unplayable</td>`
			`<td class="unplayable">Unplayable</td>`
			`<td class="unplayable">Unplayable</td>`
      `<td class="unplayable">Unplayable</td>`
		`</tr>`
		`<tr>`
			`<td><a href="http://www.logicalincrements.com/" target="_blank">Poor</a> (50)</td>`
			`<td class="unplayable">Unplayable</td>`
			`<td class="unplayable">Unplayable</td>`
			`<td class="unplayable">Unplayable</td>`
      `<td class="unplayable">Unplayable</td>`
		`</tr>`
		`<tr>`
			`<td><a href="http://www.logicalincrements.com/" target="_blank">Minimum</a> (30)</td>`
			`<td class="unplayable">Unplayable</td>`
			`<td class="unplayable">Unplayable</td>`
			`<td class="unplayable">Unplayable</td>`
      `<td class="unplayable">Unplayable</td>`
		`</tr>`
		`<tr>`
			`<td><a href="http://www.logicalincrements.com/" target="_blank">Entry</a> (00)</td>`
			`<td class="unplayable">Unplayable</td>`
			`<td class="unplayable">Unplayable</td>`
			`<td class="unplayable">Unplayable</td>`
      `<td class="unplayable">Unplayable</td>`
		`</tr>`
		`<tr>`
			`<td><a href="http://www.logicalincrements.com/" target="_blank">Modest</a> (00)</td>`
			`<td class="borderline">Borderline</td>`
			`<td class="unplayable">Unplayable</td>`
      `<td class="unplayable">Unplayable</td>`
      `<td class="unplayable">Unplayable</td>`
		`</tr>`
		`<tr>`
			`<td><a href="http://www.logicalincrements.com/" target="_blank">Fair</a> (50)</td>`
			`<td class="playable">Playable</td>`
			`<td class="playable">Playable</td>`
			`<td class="borderline">Borderline</td>`
      `<td class="borderline">Borderline</td>`
		`</tr>`
		`<tr>`
			`<td><a href="http://www.logicalincrements.com/" target="_blank">Good</a> (50)</td>`
			`<td class="smooth">Smooth</td>`
			`<td class="smooth">Smooth</td>`
			`<td class="playable">Playable</td>`
			`<td class="playable">Playable</td>`
		`</tr>`
		`<tr>`
			`<td><a href="http://www.logicalincrements.com/" target="_blank">Very Good</a> (00)</td>`
			`<td class="verysmooth">Very Smooth</td>`
			`<td class="smooth">Smooth</td>`
			`<td class="playable">Playable</td>`
			`<td class="playable">Playable</td>`
		`</tr>`
		`<tr>`
			`<td><a href="http://www.logicalincrements.com/" target="_blank">Great</a> (00)</td>`
			`<td class="verysmooth">Very Smooth</td>`
      `<td class="verysmooth">Very Smooth</td>`
			`<td class="smooth">Smooth</td>`
			`<td class="playable">Playable</td>`
		`</tr>`
		`<tr>`
			`<td><a href="http://www.logicalincrements.com/" target="_blank">Superb</a> (100)</td>`
			`<td class="verysmooth">Very Smooth</td>`
      `<td class="verysmooth">Very Smooth</td>`
			`<td class="smooth">Smooth</td>`
			`<td class="playable">Playable</td>`
		`</tr>`
		`<tr>`
			`<td><a href="http://www.logicalincrements.com/" target="_blank">Excellent</a> (300)</td>`
			`<td class="silkysmooth">Silky Smooth</td>`
			`<td class="verysmooth">Very Smooth</td>`
			`<td class="smooth">Smooth</td>`
      `<td class="smooth">Smooth</td>`
		`</tr>`
		`<tr>`
			`<td><a href="http://www.logicalincrements.com/" target="_blank">Outstanding</a> (400)</td>`
			`<td class="silkysmooth">Silky Smooth</td>`
			`<td class="verysmooth">Very Smooth</td>`
      `<td class="verysmooth">Very Smooth</td>`
			`<td class="smooth">Smooth</td>`
		`</tr>`
		`<tr>`
			`<td><a href="http://www.logicalincrements.com/" target="_blank">Exceptional</a> (750)</td>`
			`<td class="silkysmooth">Silky Smooth</td>`
			`<td class="verysmooth">Very Smooth</td>`
      `<td class="verysmooth">Very Smooth</td>`
			`<td class="smooth">Smooth</td>`
		`</tr>`
		`<tr>`
			`<td><a href="http://www.logicalincrements.com/" target="_blank">Enthusiast</a> (500)</td>`
			`<td class="silkysmooth">Silky Smooth</td>`
			`<td class="verysmooth">Very Smooth</td>`
      `<td class="verysmooth">Very Smooth</td>`
			`<td class="smooth">Smooth</td>`
		`</tr>`
		`<tr>`
			`<td><a href="http://www.logicalincrements.com/" target="_blank">Extremist</a> (300)</td>`
			`<td class="silkysmooth">Silky Smooth</td>`
      `<td class="silkysmooth">Silky Smooth</td>`
			`<td class="verysmooth">Very Smooth</td>`
			`<td class="smooth">Smooth</td>`
		`</tr>`
		`<tr>`
			`<td><a href="http://www.logicalincrements.com/" target="_blank">Monstrous</a> (000+)</td>`
			`<td class="silkysmooth">Silky Smooth</td>`
      `<td class="silkysmooth">Silky Smooth</td>`
			`<td class="verysmooth">Very Smooth</td>`
			`<td class="smooth">Smooth</td>`
		`</tr>`
	`</tbody>`
   `</table>`
`</div>`

## LEGEND CODE

`<table border="1" class="tier-legend">`
	`<tbody>`
		`<tr>`
			`<td width="20%"><b>Explanation</b></td>`
		`</tr>`
		`<tr>`
			`<td width="20%">Below 20 FPS</td>`
			`<td width="14%" class="unplayable">Unplayable</td>`
			`<td width="60%">Jerky animation, &quot;lag&quot; and &quot;stutter&quot;.</td>`
		`</tr>`
		`<tr>`
			`<td>20-30 FPS</td>`
			`<td class="borderline">Borderline</td>`
			`<td>Ok for some, too &quot;laggy&quot; for others. AKA &quot;Cinematic&quot;.</td>`
		`</tr>`
		`<tr>`
			`<td>30-45 FPS</td>`
			`<td class="playable">Playable</td>`
			`<td>Acceptable to most people. Not <b>very</b> good though!</td>`
		`</tr>`
		`<tr>`
			`<td>45-60 FPS</td>`
			`<td class="smooth">Smooth</td>`
			`<td>Fluid animation, no &quot;lag&quot;.</td>`
		`</tr>`
		`<tr>`
			`<td>60-90 FPS</td>`
			`<td class="verysmooth">Very Smooth</td>`
			`<td>Very smooth is very smooth to almost everyone.</td>`
		`</tr>`
		`<tr>`
			`<td>Above 90 FPS</td>`
			`<td class="silkysmooth">Silky Smooth</td>`
			`<td>Criminally smooth. For hardcore and professional players.</td>`
		`</tr>`
	`</tbody>`
`</table>`

Formatted code in: https://github.com/logicalincrements/frontend-angular6/issues/74

CSS (currently applied in Backend > Custom CSS)

/* PARTS Table -- use class in table element */

.table-container {
    display: block;
    width: 100%;
    overflow-x: auto;
    -ms-overflow-style: -ms-autohiding-scrollbar;
}

.partsInTable_container {
overflow: auto;
width: 100%;
}

.partsInTable tr {
  border-bottom: 1px solid #ccc;
}
.partsInTable tr:last-child {
  border-bottom: 0px;
}

p.partFootnote {
    margin-top: 10px;
    display: inline-block;
    line-height: 1.1;
    margin-left: 10px;
    font-size: 0.9rem;
}

.partsInTable span {
   display: block;
}


**Legend for Mobile**

`@media `
`only screen and (max-width: 760px),`
`(min-device-width: 768px) and (max-device-width: 1024px)  {`
  
  `.tier-legend tr td:first-child { `
		`text-align: left;`
    `padding-top: 16px;`
    `padding-bottom: 4px;`
    `font-weight: bold;`
    `font-size: 12px;`
    `padding-left: 6px;`
	`}`
  `.tier-legend tr td:nth-of-type(2) { `
    `float: left;`
    `margin-right: 8px;`
    `height: 14px;`
    `padding: 4px 6px;`
	`}`
   `.tier-legend tr td:nth-of-type(3) { `
    `padding: 3px 6px;`
	`}`

	`/* Force table to not behave like a table anymore */`
	`.tier-legend, .tier-legend thead, .tier-legend tbody, .tier-legend th, .tier-legend td, .tier-legend tr { `
		`display: block; `
	`}`
	
	`.tier-legend td { `
		`/* Behave  like a "row" */`
		`position: relative;`
		`padding-left: 50%; `
	`}`
	
	`.tier-legend td:before { `
		`/* Now like a table header */`
		`position: absolute;`
		`/* Top/left values mimic padding */`
		`top: 6px;`
		`left: 6px;`
		`width: 45%; `
		`padding-right: 10px; `
		`white-space: nowrap;`
	`}`
	
`table.tier-legend {`
  `width: 95%;`
`}`
`}`

`@media `
`only screen and (max-width: 500px) {`

    `.tier-legend tr td:nth-of-type(2) { `
      `float: none;`
    `}`
  
    `.tier-legend td { `
		  `padding-left: none; `
	  `}`
  
`}`
