<h3>Pré requis</h3>
<p>Include 'labelize.css' style in the head section</p>
<p>Jquery and 'labelize.js' plug-in inclusion at the end of the body</p>
<pre>
&lt;link rel="stylesheet" href="./css/labelize.css"&gt;  
[...]
&lt;script src="./js/jquery-2.1.4.js"&gt;&lt;/script&gt;
&lt;script src="./js/labelize.js"&gt;&lt;/script&gt;</pre>
<h3>HTML</h3>
<pre>
&lt;input type="text" class="labelize" required data-label="Nom*"&gt;
&lt;input type="text" class="labelize" required data-label="Prénom*"&gt;
&lt;input type="email" class="labelize" data-label="E-mail*"&gt;
&lt;input type="tel" pattern="^(?:0|\(?\+33\)?\s?|0033\s?)[1-79](?:[\.\-\s]?\d\d){4}$" class="labelize" data-label="Tel"&gt;</pre>
    
<h3>JavaScript</h3>
<pre>
//Instantiate plug-in + custom options
$(".labelize").labelize({
colorIn : "#0070e0",
colorOut : "#888888",
border : "solid 1px #888",
width:"200px",
height:"50px",
    label:{
      "top":"40px",
      "font-size":"20px"
    }
});</pre>

<h3>Documentation</h3>
<p>
    <ul>
        <li><pre>colorIn : "string"</pre> <b>required</b> - color of the label when the input is focused</li>
        <li><pre>colorOut : "string"</pre> <b>required</b> - color of the label when the input is not focused</li>
        <li><pre>border : "string"</pre> border of the input</li>
        <li><pre>width : "string"</pre> width of the input</li>
        <li><pre>height : "string"</pre> height of the input</li>
        <li><pre>label {} : ["string"]</pre> here you can set all the css of the label css property must be a string and must exist in css</li>
    </ul>
</p>

<footer>&copy; Alexis Nivelle</footer>