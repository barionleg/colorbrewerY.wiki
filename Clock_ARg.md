[Clock_ARg
](https://github.com/barionleg/colorbrewerY/wiki/Clock_ARg)


https://codepen.io/barionleg/pen/empOPYo

https://codepen.io/barionleg/full/empOPYo

![image](https://github.com/user-attachments/assets/ebb3bfd7-f066-42de-9dbf-52bcf972ef95)

https://codepen.io/barionleg/pen/WbQegVJ

https://codepen.io/barionleg/full/WbQegVJ

![image](https://github.com/user-attachments/assets/f719bbce-2ab2-4f03-abab-234677ad125f)

https://codepen.io/barionleg/pen/VYYdYZJ

https://codepen.io/barionleg/full/VYYdYZJ

![image](https://github.com/user-attachments/assets/bd20545e-c445-421d-b610-5759a32e9630)

https://barionleg.github.io/colorbrewerY/Clock/index3.html

![image](https://github.com/user-attachments/assets/4fe4d28e-1dff-402c-89dd-75fb925f300b)

https://barionleg.github.io/colorbrewerY/Clock/d3earclock.html

![image](https://github.com/user-attachments/assets/840258f8-72c8-48ee-9c98-bd6f973721f5)

https://barionleg.github.io/colorbrewerY/Clock/d3earclock.html

![image](https://github.com/user-attachments/assets/77254317-028a-497f-b537-286f805beb0b)

https://github.com/barionleg/color-wheel/wiki

![image](https://github.com/user-attachments/assets/268ee68c-1ac7-4ac8-aea4-f02934766d57)


calculations:  https://www.rapidtables.com/convert/color/rgb-to-hsl.html

<html>
<body>
<!--StartFragment-->
<div id="doc">
--
<!-- #BeginEditable "doctext" -->
<h1>RGB to HSL color conversion</h1>
<!--
<p>RGB to HSL color space converter and conversion formula.</p>
<h3>RGB to HSL converter</h3>
-->
<p>Enter red, green and blue color levels (0..255) and press the <i>Convert</i> button:</p>
<form name="calcform" class="yui3-skin-sam">
<table class="calc2">
<tr>
<td>Enter red color (R):</td>
<td class="math"><input type="number" min="0" max="255" step="1" name="r" id="r" class="intext" style="width:150px" placeholder="0" autofocus></td>
<td style="padding-left:10px"><div id="s1"></div></td>
</tr>
<tr>
<td>Enter green color (G):</td>
<td class="math"><input type="number" min="0" max="255" step="1" name="g" id="g" class="intext" style="width:150px" placeholder="0"></td>
<td style="padding-left:10px"><div id="s2"></div></td>
</tr>
<tr>
<td>Enter blue color (B):</td>
<td class="math"><input type="number" min="0" max="255" step="1" name="b" id="b" class="intext" style="width:150px" placeholder="0"></td>
<td style="padding-left:10px"><div id="s3"></div></td>
</tr>
<tr>
<td>&nbsp;</td>
<td><input onclick="calc()" type="button" value="Convert" class="btn"> <input onclick="clr()" type="button" value="Reset" class="btn"></td>
<td>&nbsp;</td>
</tr>
<tr>
<td>Hue (H):</td>
<td class="math"><input type="text" name="h" class="outtext" style="width:150px" readonly="readonly"> &deg;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>Saturation (S):</td>
<td class="math"><input type="text" name="s" class="outtext" style="width:150px" readonly="readonly">%</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>Lightness (L):</td>
<td class="math"><input type="text" name="l" class="outtext" style="width:150px" readonly="readonly">%</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>Color preview:</td>
<td class="math"><input name="color" style="height:50px; width:150px; border:1px solid black" readonly="readonly"></td>
<td>&nbsp;</td>
</tr>
</table>
</form>
<p><a href="hsl-to-rgb.html">HSL to RGB conversion &#9658;</a></p>
<h3>RGB to HSL conversion formula</h3>
<p>The <i>R</i>,<i>G</i>,<i>B</i> values are divided by 255 to change the range from 0..255 to 0..1:</p>
<p class="math"><i>R</i>' = <i>R</i>/255</p>
<p class="math"><i>G</i>' = <i>G</i>/255</p>
<p class="math"><i>B</i>' = <i>B</i>/255</p>
<p class="math"><i>Cmax</i> = max(<i>R</i>', <i>G</i>', <i>B</i>')</p>
<p class="math"><i>Cmin</i> = min(<i>R</i>', <i>G</i>', <i>B</i>')</p>
<p class="math">&#916; = <i>Cmax</i> - <i>Cmin</i></p>
<p>&nbsp;</p>
<p>Hue calculation:</p>
<p><img alt="" height="85" src="rgb-to-hsv/hue-calc2.gif" width="286"></p>
<p>&nbsp;</p>
<p>Saturation calculation:</p>
<p><img border="0" src="rgb-to-hsl/sat-calc.gif" width="226" height="55"></p>
<p>&nbsp;</p>
<p>Lightness calculation:</p>
<p class="math"><i>L</i> = (<i>Cmax + Cmin</i>) / 2</p>
<h3>RGB to HSL color table</h3>
<table class="dtable">
<tr>
<th>Color</th>
<th>Color<p>name</th>
<th>Hex</th>
<th>(R,G,B)</th>
<th>(H,S,L)</th>
</tr>
<tr>
<td style="background-color:#000000">&nbsp;</td>
<td>Black</td>
<td>#000000</td>
<td>(0,0,0)</td>
<td>(0&deg;,0%,0%)</td>
</tr>
<tr>
<td style="background-color:#FFFFFF">&nbsp;</td>
<td>White</td>
<td>#FFFFFF</td>
<td>(255,255,255)</td>
<td>(0&deg;,0%,100%)</td>
</tr>
<tr>
<td style="background-color:#FF0000">&nbsp;</td>
<td>Red</td>
<td>#FF0000</td>
<td>(255,0,0)</td>
<td>(0&deg;,100%,50%)</td>
</tr>
<tr>
<td style="background-color:#00FF00">&nbsp;</td>
<td>Lime</td>
<td>#00FF00</td>
<td>(0,255,0)</td>
<td>(120&deg;,100%,50%)</td>
</tr>
<tr>
<td style="background-color:#0000FF">&nbsp;</td>
<td>Blue</td>
<td>#0000FF</td>
<td>(0,0,255)</td>
<td>(240&deg;,100%,50%)</td>
</tr>
<tr>
<td style="background-color:#FFFF00">&nbsp;</td>
<td>Yellow</td>
<td>#FFFF00</td>
<td>(255,255,0)</td>
<td>(60&deg;,100%,50%)</td>
</tr>
<tr>
<td style="background-color:#00FFFF">&nbsp;</td>
<td>Cyan</td>
<td>#00FFFF</td>
<td>(0,255,255)</td>
<td>(180&deg;,100%,50%)</td>
</tr>
<tr>
<td style="background-color:#FF00FF">&nbsp;</td>
<td>Magenta</td>
<td>#FF00FF</td>
<td>(255,0,255)</td>
<td>(300&deg;,100%,50%)</td>
</tr>
<tr>
<td style="background-color:#BFBFBF">&nbsp;</td>
<td>Silver</td>
<td>#BFBFBF</td>
<td>(191,191,191)</td>
<td>(0&deg;,0%,75%)</td>
</tr>
<tr>
<td style="background-color:#808080">&nbsp;</td>
<td>Gray</td>
<td>#808080</td>
<td>(128,128,128)</td>
<td>(0&deg;,0%,50%)</td>
</tr>
<tr>
<td style="background-color:#800000">&nbsp;</td>
<td>Maroon</td>
<td>#800000</td>
<td>(128,0,0)</td>
<td>(0&deg;,100%,25%)</td>
</tr>
<tr>
<td style="background-color:#808000">&nbsp;</td>
<td>Olive</td>
<td>#808000</td>
<td>(128,128,0)</td>
<td>(60&deg;,100%,25%)</td>
</tr>
<tr>
<td style="background-color:#008000">&nbsp;</td>
<td>Green</td>
<td>#008000</td>
<td>(0,128,0)</td>
<td>(120&deg;,100%,25%)</td>
</tr>
<tr>
<td style="background-color:#800080">&nbsp;</td>
<td>Purple</td>
<td>#800080</td>
<td>(128,0,128)</td>
<td>(300&deg;,100%,25%)</td>
</tr>
<tr>
<td style="background-color:#008080">&nbsp;</td>
<td>Teal</td>
<td>#008080</td>
<td>(0,128,128)</td>
<td>(180&deg;,100%,25%)</td>
</tr>
<tr>
<td style="background-color:#000080">&nbsp;</td>
<td>Navy</td>
<td>#000080</td>
<td>(0,0,128)</td>
<td>(240&deg;,100%,25%)</td>
</tr>
</table>

<!--EndFragment-->
</body>
</html><div id="doc">
	<!-- #BeginEditable "doctext" -->
		<h1>RGB to HSL color conversion</h1>
		<!--
		<p>RGB to HSL color space converter and conversion formula.</p>
		<h3>RGB to HSL converter</h3>
		-->
		<p>Enter red, green and blue color levels (0..255) and press the <i>Convert</i> button:</p>
		<form name="calcform" class="yui3-skin-sam">
		<table class="calc2">
			<tr>
				<td>Enter red color (R):</td>
				<td class="math"><input type="number" min="0" max="255" step="1" name="r" id="r" class="intext" style="width:150px" placeholder="0" autofocus></td>
				<td style="padding-left:10px"><div id="s1"></div></td>
			</tr>
			<tr>
				<td>Enter green color (G):</td>
				<td class="math"><input type="number" min="0" max="255" step="1" name="g" id="g" class="intext" style="width:150px" placeholder="0"></td>
				<td style="padding-left:10px"><div id="s2"></div></td>
			</tr>
			<tr>
				<td>Enter blue color (B):</td>
				<td class="math"><input type="number" min="0" max="255" step="1" name="b" id="b" class="intext" style="width:150px" placeholder="0"></td>
				<td style="padding-left:10px"><div id="s3"></div></td>
			</tr>
			<tr>
				<td>&nbsp;</td>
					<td><input onclick="calc()" type="button" value="Convert" class="btn"> <input onclick="clr()" type="button" value="Reset" class="btn"></td>
				<td>&nbsp;</td>
			</tr>
			<tr>
				<td>Hue (H):</td>
				<td class="math"><input type="text" name="h" class="outtext" style="width:150px" readonly="readonly"> &deg;</td>
				<td>&nbsp;</td>
			</tr>
			<tr>
				<td>Saturation (S):</td>
				<td class="math"><input type="text" name="s" class="outtext" style="width:150px" readonly="readonly">%</td>
				<td>&nbsp;</td>
			</tr>
			<tr>
				<td>Lightness (L):</td>
				<td class="math"><input type="text" name="l" class="outtext" style="width:150px" readonly="readonly">%</td>
				<td>&nbsp;</td>
			</tr>
			<tr>
				<td>Color preview:</td>
				<td class="math"><input name="color" style="height:50px; width:150px; border:1px solid black" readonly="readonly"></td>
				<td>&nbsp;</td>
			</tr>
		</table>
		</form>
		<p><a href="[hsl-to-rgb.html](https://www.rapidtables.com/convert/color/hsl-to-rgb.html)">HSL to RGB conversion &#9658;</a></p>
		<h3>RGB to HSL conversion formula</h3>
		<p>The <i>R</i>,<i>G</i>,<i>B</i> values are divided by 255 to change the range from 0..255 to 0..1:</p>
		<p class="math"><i>R</i>' = <i>R</i>/255</p>
		<p class="math"><i>G</i>' = <i>G</i>/255</p>
		<p class="math"><i>B</i>' = <i>B</i>/255</p>
		<p class="math"><i>Cmax</i> = max(<i>R</i>', <i>G</i>', <i>B</i>')</p>
		<p class="math"><i>Cmin</i> = min(<i>R</i>', <i>G</i>', <i>B</i>')</p>
		<p class="math">&#916; = <i>Cmax</i> - <i>Cmin</i></p>
		<p>&nbsp;</p>
		<p>Hue calculation:</p>
		<p><img alt="" height="85" src="[rgb-to-hsv/hue-calc2.gif](https://www.rapidtables.com/convert/color/rgb-to-hsv/hue-calc2.gif)" width="286"></p>
		<p>&nbsp;</p>
		<p>Saturation calculation:</p>
		<p><img border="0" src="[rgb-to-hsl/sat-calc.gif](https://www.rapidtables.com/convert/color/rgb-to-hsl/sat-calc.gif)" width="226" height="55"></p>
		<p>&nbsp;</p>
		<p>Lightness calculation:</p>
		<p class="math"><i>L</i> = (<i>Cmax + Cmin</i>) / 2</p>
		<h3>RGB to HSL color table</h3>
		<table class="dtable">
			<tr>
				<th>Color</th>
				<th>Color<p>name</th>
				<th>Hex</th>
				<th>(R,G,B)</th>
				<th>(H,S,L)</th>
			</tr>
			<tr>
				<td style="background-color:#000000">&nbsp;</td>
				<td>Black</td>
				<td>#000000</td>
				<td>(0,0,0)</td>
				<td>(0&deg;,0%,0%)</td>
			</tr>
			<tr>
				<td style="background-color:#FFFFFF">&nbsp;</td>
				<td>White</td>
				<td>#FFFFFF</td>
				<td>(255,255,255)</td>
				<td>(0&deg;,0%,100%)</td>
			</tr>
			<tr>
				<td style="background-color:#FF0000">&nbsp;</td>
				<td>Red</td>
				<td>#FF0000</td>
				<td>(255,0,0)</td>
				<td>(0&deg;,100%,50%)</td>
			</tr>
			<tr>
				<td style="background-color:#00FF00">&nbsp;</td>
				<td>Lime</td>
				<td>#00FF00</td>
				<td>(0,255,0)</td>
				<td>(120&deg;,100%,50%)</td>
			</tr>
			<tr>
				<td style="background-color:#0000FF">&nbsp;</td>
				<td>Blue</td>
				<td>#0000FF</td>
				<td>(0,0,255)</td>
				<td>(240&deg;,100%,50%)</td>
			</tr>
			<tr>
				<td style="background-color:#FFFF00">&nbsp;</td>
				<td>Yellow</td>
				<td>#FFFF00</td>
				<td>(255,255,0)</td>
				<td>(60&deg;,100%,50%)</td>
			</tr>
			<tr>
				<td style="background-color:#00FFFF">&nbsp;</td>
				<td>Cyan</td>
				<td>#00FFFF</td>
				<td>(0,255,255)</td>
				<td>(180&deg;,100%,50%)</td>
			</tr>
			<tr>
				<td style="background-color:#FF00FF">&nbsp;</td>
				<td>Magenta</td>
				<td>#FF00FF</td>
				<td>(255,0,255)</td>
				<td>(300&deg;,100%,50%)</td>
			</tr>
			<tr>
				<td style="background-color:#BFBFBF">&nbsp;</td>
				<td>Silver</td>
				<td>#BFBFBF</td>
				<td>(191,191,191)</td>
				<td>(0&deg;,0%,75%)</td>
			</tr>
			<tr>
				<td style="background-color:#808080">&nbsp;</td>
				<td>Gray</td>
				<td>#808080</td>
				<td>(128,128,128)</td>
				<td>(0&deg;,0%,50%)</td>
			</tr>
			<tr>
				<td style="background-color:#800000">&nbsp;</td>
				<td>Maroon</td>
				<td>#800000</td>
				<td>(128,0,0)</td>
				<td>(0&deg;,100%,25%)</td>
			</tr>
			<tr>
				<td style="background-color:#808000">&nbsp;</td>
				<td>Olive</td>
				<td>#808000</td>
				<td>(128,128,0)</td>
				<td>(60&deg;,100%,25%)</td>
			</tr>
			<tr>
				<td style="background-color:#008000">&nbsp;</td>
				<td>Green</td>
				<td>#008000</td>
				<td>(0,128,0)</td>
				<td>(120&deg;,100%,25%)</td>
			</tr>
			<tr>
				<td style="background-color:#800080">&nbsp;</td>
				<td>Purple</td>
				<td>#800080</td>
				<td>(128,0,128)</td>
				<td>(300&deg;,100%,25%)</td>
			</tr>
			<tr>
				<td style="background-color:#008080">&nbsp;</td>
				<td>Teal</td>
				<td>#008080</td>
				<td>(0,128,128)</td>
				<td>(180&deg;,100%,25%)</td>
			</tr>
			<tr>
				<td style="background-color:#000080">&nbsp;</td>
				<td>Navy</td>
				<td>#000080</td>
				<td>(0,0,128)</td>
				<td>(240&deg;,100%,25%)</td>
			</tr>
		</table>