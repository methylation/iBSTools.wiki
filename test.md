<!DOCTYPE html>
<html>
<head>
<style>
@charset "utf-8";

html { font-size: 100%; overflow-y: scroll; -webkit-text-size-adjust: 100%; -ms-text-size-adjust: 100%; }

/* Markdown */

body{
    color:#444;
    font-family:Georgia, Palatino, 'Palatino Linotype', Times, 'Times New Roman', serif;
    font-size:13px;
    line-height:1.5em;
    padding:1em;
    margin:auto;
    max-width:42em;
    background:#fefefe;
}
 
h1, h2, h3, h4, h5, h6 {
    font-weight: bold;
}
 
h1 {
    color: #000000;
    font-size: 28px;
}
 
h2 {
    border-bottom: 2px solid #CCCCCC;
    color: #000000;
    font-size: 24px;
}
 
h3 {
    /*border-bottom: 2px solid #CCCCCC;*/
    font-size: 18px;
}
 
h4 {
    font-size: 16px;
}
 
h5 {
    font-size: 14px;
}
 
h6 {
    color: #777777;
    background-color: inherit;
    font-size: 14px;
}
 
hr {
    height: 0.2em;
    border: 0;
    color: #CCCCCC;
    background-color: #CCCCCC;
}
 
p, blockquote, ul, ol, dl, li, table, pre {
    margin: 15px 0;
}
 
p{          /*Text*/
    text-indent: 2em;
    margin:1em 0;
}

p.italic{   /*Figure legend*/
    text-indent: 2em;
    margin:1em 0;
    font-style:italic;
}
 
pre { 
    font-family: Consolas, Monaco, Andale Mono, monospace;
    background-color: #F8F8F8;    
    border: 1px solid #CCCCCC;
    border-radius: 3px;
    overflow: auto;
    padding: 5px;
}
 
pre code {
    background-color: #F8F8F8;
    border: none;    
    padding: 0;
}
 
code {
    font-family: Consolas, Monaco, Andale Mono, monospace;
    background-color:#F8F8F8;
    border: 1px solid #CCCCCC;
    border-radius: 3px;
    padding: 0 0.2em;
    line-height: 1;
}
 
pre > code {
    border: 0;
    margin: 0;
    padding: 0;
}
 
 
a{ color: #0645ad; text-decoration:none;}
a:visited{ color: #0b0080; }
a:hover{ color: #06e; }
a:active{ color:#faa700; }
a:focus{ outline: thin dotted; }
a:hover, a:active{ outline: 0; }
 
::-moz-selection{background:rgba(255,255,0,0.3);color:#000}
::selection{background:rgba(255,255,0,0.3);color:#000}
 
a::-moz-selection{background:rgba(255,255,0,0.3);color:#0645ad}
a::selection{background:rgba(255,255,0,0.3);color:#0645ad}
 
blockquote{
    color:#666666;
    margin:0;
    padding-left: 3em;
    border-left: 0.5em #EEE solid;
}
 
ul, ol { margin: 1em 0; padding: 0 0 0 2em; }
li p:last-child { margin:0 }
dd { margin: 0 0 0 2em; }
 
img { border: 0; -ms-interpolation-mode: bicubic; vertical-align: middle; max-width:100%;}
 
@media only screen and (min-width: 480px) {
    body{font-size:14px;}
}
 
@media only screen and (min-width: 768px) {
    body{font-size:16px;}
}

/* table */

table {
    *border-collapse: collapse; /* IE7 and lower */
    border-spacing: 0;
    width: 100%;    
}

.bordered {
    border: solid #ccc 1px;
    -moz-border-radius: 6px;
    -webkit-border-radius: 6px;
    border-radius: 6px;
    -webkit-box-shadow: 0 1px 1px #ccc; 
    -moz-box-shadow: 0 1px 1px #ccc; 
    box-shadow: 0 1px 1px #ccc;         
}

.bordered tr:hover {
    background: #fbf8e9;
    -o-transition: all 0.1s ease-in-out;
    -webkit-transition: all 0.1s ease-in-out;
    -moz-transition: all 0.1s ease-in-out;
    -ms-transition: all 0.1s ease-in-out;
    transition: all 0.1s ease-in-out;     
}    
    
.bordered td, .bordered th {
    border-left: 1px solid #ccc;
    border-top: 1px solid #ccc;
    padding: 10px;
    text-align: left;    
}

.bordered th {
    background-color: #dce9f9;
    background-image: -webkit-gradient(linear, left top, left bottom, from(#ebf3fc), to(#dce9f9));
    background-image: -webkit-linear-gradient(top, #ebf3fc, #dce9f9);
    background-image:    -moz-linear-gradient(top, #ebf3fc, #dce9f9);
    background-image:     -ms-linear-gradient(top, #ebf3fc, #dce9f9);
    background-image:      -o-linear-gradient(top, #ebf3fc, #dce9f9);
    background-image:         linear-gradient(top, #ebf3fc, #dce9f9);
    -webkit-box-shadow: 0 1px 0 rgba(255,255,255,.8) inset; 
    -moz-box-shadow:0 1px 0 rgba(255,255,255,.8) inset;  
    box-shadow: 0 1px 0 rgba(255,255,255,.8) inset;        
    border-top: none;
    text-shadow: 0 1px 0 rgba(255,255,255,.5); 
}

.bordered td:first-child, .bordered th:first-child {
    border-left: none;
}

.bordered th:first-child {
    -moz-border-radius: 6px 0 0 0;
    -webkit-border-radius: 6px 0 0 0;
    border-radius: 6px 0 0 0;
}

.bordered th:last-child {
    -moz-border-radius: 0 6px 0 0;
    -webkit-border-radius: 0 6px 0 0;
    border-radius: 0 6px 0 0;
}

.bordered th:only-child{
    -moz-border-radius: 6px 6px 0 0;
    -webkit-border-radius: 6px 6px 0 0;
    border-radius: 6px 6px 0 0;
}

.bordered tr:last-child td:first-child {
    -moz-border-radius: 0 0 0 6px;
    -webkit-border-radius: 0 0 0 6px;
    border-radius: 0 0 0 6px;
}

.bordered tr:last-child td:last-child {
    -moz-border-radius: 0 0 6px 0;
    -webkit-border-radius: 0 0 6px 0;
    border-radius: 0 0 6px 0;
}



/*----------------------*/

.zebra td, .zebra th {
    padding: 10px;
    border-bottom: 1px solid #f2f2f2;    
}

.zebra tbody tr:nth-child(even) {
    background: #f5f5f5;
    -webkit-box-shadow: 0 1px 0 rgba(255,255,255,.8) inset; 
    -moz-box-shadow:0 1px 0 rgba(255,255,255,.8) inset;  
    box-shadow: 0 1px 0 rgba(255,255,255,.8) inset;        
}

.zebra th {
    text-align: left;
    text-shadow: 0 1px 0 rgba(255,255,255,.5); 
    border-bottom: 1px solid #ccc;
    background-color: #eee;
    background-image: -webkit-gradient(linear, left top, left bottom, from(#f5f5f5), to(#eee));
    background-image: -webkit-linear-gradient(top, #f5f5f5, #eee);
    background-image:    -moz-linear-gradient(top, #f5f5f5, #eee);
    background-image:     -ms-linear-gradient(top, #f5f5f5, #eee);
    background-image:      -o-linear-gradient(top, #f5f5f5, #eee); 
    background-image:         linear-gradient(top, #f5f5f5, #eee);
}

.zebra th:first-child {
    -moz-border-radius: 6px 0 0 0;
    -webkit-border-radius: 6px 0 0 0;
    border-radius: 6px 0 0 0;  
}

.zebra th:last-child {
    -moz-border-radius: 0 6px 0 0;
    -webkit-border-radius: 0 6px 0 0;
    border-radius: 0 6px 0 0;
}

.zebra th:only-child{
    -moz-border-radius: 6px 6px 0 0;
    -webkit-border-radius: 6px 6px 0 0;
    border-radius: 6px 6px 0 0;
}

.zebra tfoot td {
    border-bottom: 0;
    border-top: 1px solid #fff;
    background-color: #f1f1f1;  
}

.zebra tfoot td:first-child {
    -moz-border-radius: 0 0 0 6px;
    -webkit-border-radius: 0 0 0 6px;
    border-radius: 0 0 0 6px;
}

.zebra tfoot td:last-child {
    -moz-border-radius: 0 0 6px 0;
    -webkit-border-radius: 0 0 6px 0;
    border-radius: 0 0 6px 0;
}

.zebra tfoot td:only-child{
    -moz-border-radius: 0 0 6px 6px;
    -webkit-border-radius: 0 0 6px 6px
    border-radius: 0 0 6px 6px
}
</style>
</head>

<body>
<h1 style="color:#4876FF">Refumr Outputs</h1>
<h3>1. Samples Sumamry</h3>
<p>&#9;There are total 5 samples. The files list and pattern regions counts are showed below:</p>
<table class="zebra">
  <tr>
    <th>File List</th>
    <th>UMR counts</th>
	<th>IMR counts</th>
	<th>FMR counts</th>
  </tr>
  <tr>
    <td>H1_methy.wig</td>
    <td>28307</td>
    <td>4868</td>
    <td>617756</td>
  </tr>
  <tr>
    <td>H9_methy.wig</td>
    <td>33178</td>
    <td>10058</td>
    <td>609154</td>
  </tr>
  <tr>
    <td>HCC1954_methy.wig</td>
    <td>268853</td>
    <td>12653</td>
    <td>391583</td>
  </tr>
  <tr>
    <td>Hmec_methy.wig</td>
    <td>98755</td>
    <td>12960</td>
    <td>509578</td>
  </tr>
  <tr>
    <td>IMR90_methy.wig</td>
    <td>127455</td>
    <td>28348</td>
    <td>394102</td>
  </tr>
</table>

<h3>2. Reference UMR Sumamry</h3>
<p>&#9;There are total 44650 reference unmethylated regions have been identified. The length distribution of these regions is showed below:</p>
<img src="./density.jpg" alt="length distribution" width=600 >
<p class="italic">&#9;Fig 1. The green line represents the distribution of refumr.</p>

<h3>3. Output</h3>
<p>The output ".bed" file are stored in <code>/home/wangxy2014y/outdir</code>.Bed(Browser Extensible Data) format provides a flexible way to display on UCSC.</p>
<p>&#9;In another way, bed can converted into bigbed by using <code>bedToBigBed</code>. The command line is like this:</p>
<pre>$bedToBigBed -as=bed.as -type=bed9 ref_UM.bed hg19.chrom.sizes outdir/ref_UM.bb</pre>
<p class="italic">&#9;hg19.chrom.sizes can download here.</p>


</body>
</html>
