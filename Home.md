# Welcome to the i18n-iamx-html wiki!

### **The current setup is between English and Chinese. You can easily change this.**

1. Change the icon from "zh" to your language code in _index.html_.

`<li><a>
    <i style="display: block;" class="fa fa-language translate" id="zh" onclick="toggle_visibility('zh'); toggle_visibility('en')"></i>
</a></li>
<li><a>
    <i style="display: none;" class="fa fa-language translate" id="en" onclick="toggle_visibility('en'); toggle_visibility('zh')"></i>
</a></li>`

2. You no longer need to change it as well in the script at the bottom of the index.

`    function toggle_visibility(id) {
       var e = document.getElementById(id);
       if(e.style.display == 'block')
          e.style.display = 'none';
       else
          e.style.display = 'block';
    }`

3. In the i18n folder, you should find a file named i18n.js which contains all the keywords for the text. Only change the second value.

`/*! i18n v0.1 | (c) 2016, 2016 Andrés Arrieta MIT LICENSE*/
var arrLang = {
	'en' : {
		'engineer' : 'Engineer',
	},
	'zh' : {
		'engineer' : '工程师',
}`

4. Don't forget that the original language must be changed both in index.html and i18n.js. Yes it's a nuisance and I will fix that later. Or better yet, send your code! 😄 



