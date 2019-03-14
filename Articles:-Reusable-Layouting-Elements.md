These are elements you can reuse in articles for layouting parts and text.

## Headline + Text (using section headers)

Frontend: 

![](https://s3-us-west-1.amazonaws.com/images.logicalincrements.com/wiki/wiki_layouting__text-text.JPG)

Backend:

![](https://s3-us-west-1.amazonaws.com/images.logicalincrements.com/wiki/wiki_layouting__text-text_backend.JPG)

Code:

`<p>Aftermarket HSFs cost money, but are typically much quieter, and have better heat dissipation, meaning you can overclock heavily. If the stock HSF is good enough, you do not need an aftermarket HSF.</p>`

***

## Image + Text

(Example below with Section headline for context. For "Runner up" just use the same structure, but with image at 70% instead of 80%, and with H4 instead of H3 for the titles)

Frontend: 

![](https://s3-us-west-1.amazonaws.com/images.logicalincrements.com/wiki/wiki_layouting__image-text.JPG)

Backend:

![](https://s3-us-west-1.amazonaws.com/images.logicalincrements.com/wiki/wiki_layouting__image-text_backend.JPG)

Code:

`<div class="row">`
`<div class="col-md-3">`
`<p>&nbsp;<img alt="" src="https://s3-us-west-1.amazonaws.com/images.logicalincrements.com/parts/best-gpu-rtx-2080-ti.jpg" style="width: 80%;" /></p>`
`</div>`

`<div class="col-md-6">`
`<h3><a href="http://www.tkqlhce.com/click-5961731-10440897?sid=0&amp;url=https://www.newegg.com/Product/Product.aspx?Item=N82E16814487402" rel="nofollow" target="_blank">RTX 2080 Ti</a>&nbsp;(200)</h3>`

`<p>While technically the best single graphics card on the market is the&nbsp;<a href="http://www.tkqlhce.com/click-5961731-10440897?sid=0&amp;url=https://www.newegg.com/Product/Product.aspx?Item=N82E16814487402" rel="nofollow" target="_blank">RTX 2080 Ti</a>&nbsp;by a reasonable margin, its price-to-performance ratio is one of the worst among all recent consumer-grade graphics cards.</p>`

`<p>Users considering this option should also look into prices for getting two GTX 1080 or two GTX 1080 Ti cards and running them in SLI instead.</p>`
`</div>`

`<div class="col-md-3">&nbsp;</div>`
`</div>`

***

## Table (standalone)

Please use class `partsInTable`.
Example: http://angular6.frontend.logicalincrements.com.s3-website-us-west-1.amazonaws.com/build-pc-case-comparison-chart

Frontend: 

![](https://s3-us-west-1.amazonaws.com/images.logicalincrements.com/wiki/wiki_layouting__table1.JPG)

Backend:

![](https://s3-us-west-1.amazonaws.com/images.logicalincrements.com/wiki/wiki_layouting__table1_backend.JPG)

Code:

`<table align="left" border="0" cellpadding="10" cellspacing="0" class="partsInTable" style="width: 100%;">`
	`<tbody>`
		`<tr>`
			`<td><b>Brand</b></td>`
			`<td><span><b>Budget</b></span><span>(<em>-0</em>)</span></td>`
			`<td><span><b>Mid-tier</b></span><span>(<em>0-30</em>)</span></td>`
			`<td><span><b>High-end</b></span><span>(<em>30-90</em>)</span></td>`
			`<td><span><b>Luxury</b></span><span>(<em>&gt;90</em>)</span></td>`
		`</tr>`
		`<tr>`
			`<td><em>Antec</em></td>`
			`<td>`
			`<p><a data-tooltip-content-id="AntecGSOne" href="http://buy.geni.us/Proxy.ashx?TSID=29978&amp;GR_URL=http%3A%2F%2Fwww.amazon.com%2Fdp%2FB006TVQU6C%2F%3Ftag%3Dli-org-guide-case-20&amp;dtb=1" rel="nofollow" target="_blank">GS One</a><br />`
			`<a data-tooltip-content-id="Antec302" href="http://buy.geni.us/Proxy.ashx?TSID=29978&amp;GR_URL=http%3A%2F%2Fwww.amazon.com%2Fdp%2FB006TVQTHW%2F%3Ftag%3Dli-org-guide-case-20&amp;dtb=1" rel="nofollow" target="_blank">302</a><br />`
			`<a data-tooltip-content-id="AntecDF500" href="http://buy.geni.us/Proxy.ashx?TSID=29978&amp;GR_URL=https%3A%2F%2Fwww.amazon.com%2Fdp%2FB07B4QHBKS%3Ftag%3Dli-org-guide-case-20&amp;dtb=1" rel="nofollow" target="_blank">DF500</a></p>`
			`</td>`
			`<td>`
			`<p><a data-tooltip-content-id="AntecGX500" href="http://buy.geni.us/Proxy.ashx?TSID=29978&amp;GR_URL=http%3A%2F%2Fwww.amazon.com%2Fdp%2FB00FF1GF9O%2F%3Ftag%3Dli-org-guide-case-20&amp;dtb=1" rel="nofollow" target="_blank">GX500</a><br />`
			`<a data-tooltip-content-id="Antec300" href="http://buy.geni.us/Proxy.ashx?TSID=29978&amp;GR_URL=http%3A%2F%2Fwww.amazon.com%2Fdp%2FB000GQMHBI%2F%3Ftag%3Dli-org-guide-case-20&amp;dtb=1" rel="nofollow" target="_blank">300</a><br />`
			`<a data-tooltip-content-id="Antec900" href="http://buy.geni.us/Proxy.ashx?TSID=29978&amp;GR_URL=http%3A%2F%2Fwww.amazon.com%2Fdp%2FB000I5JHB0%2F%3Ftag%3Dli-org-guide-case-20&amp;dtb=1" rel="nofollow" target="_blank">900</a></p>`
			`</td>`
			`<td>&nbsp;</td>`
			`<td>&nbsp;</td>`
		`</tr>`
	`</tbody>`
`</table>`