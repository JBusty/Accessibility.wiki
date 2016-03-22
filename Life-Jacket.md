<h2>The goal</h2>
The goal of this project is to help developers achieve a minimum level of 508 compliance, without the need to modify hundreds of lines of HTML.

<h2>What it does</h2>
Once the DOM is ready, the script searches the pages for certain elements that contain missing attributes necessary for 508 compliance. The script will then add in a suitable value for said missing attribute, based off of a variety of factors. 

<h2>How to use</h2>
Simply reference the lifeJacket.js script and invoke the function once the document is ready.
<pre>
&lt;script type="text/javascript" src="lifeJacket.min.js"&gt;&lt;/script&gt;

&lt;script type="text/javascript"&gt;
	$(window).load(function(){
		lifeJacket();
	});
&lt;/script&gt;
</pre>