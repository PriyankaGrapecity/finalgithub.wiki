<p>Spread.Views is a comprehensive grid control that lets you design web application's front end where user can combine&nbsp;multiple grid layout features
along with row templates, multiple grouping strategies, DAX like calculations, better touch experiences and various other powerful features.</p>

<p>In this example,a basic grid is created using Spread.Views without defining any columns. Spread.Views generated columns automatically as&nbsp;shown
below:</p>

<p>&nbsp;<img style="WIDTH: 586px; HEIGHT: 411px" border="0" alt="" src="images/basic1.PNG" width="524" height="411" /></p>

<h3>Use the following steps to add a basic grid to a browser page.</h3>

<ol>
    <li>Add JavaScript to the HTML page. The following code is a general example.<br />
        <br />

        <innovasys:widget type="Colorized Example Code From File" layout="block">
            <innovasys:widgetproperty layout="block" name="Content">Type your example code here. It will be automatically colorized when you switch to Preview
            or build the help system.</innovasys:widgetproperty>

            <innovasys:widgetproperty layout="inline" name="Title">HTML</innovasys:widgetproperty>

            <innovasys:widgetproperty layout="inline" name="LanguageName">HTML</innovasys:widgetproperty>

            <innovasys:widgetproperty layout="inline" name="Filename">CodeSamples\views_sample1\views_sample1\101_intro.html</innovasys:widgetproperty>

            <innovasys:widgetproperty layout="inline" name="Region">main</innovasys:widgetproperty>
        </innovasys:widget><br />
    </li>

    <li>Add&nbsp;reference scripts. Spread.Views provides minified and debugged versions of the scripts.<br />
        The "<strong>dataview.js</strong>" supports the core features of Spread.Views and "<strong>zepto.js"</strong> is for the foundation of
        Spread.Views.<br />
        <br />

   ```Javascript
<script src="https://cdnjs.cloudflare.com/ajax/libs/lodash.js/3.10.1/lodash.min.js" type="text/javascript"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/zepto/1.1.6/zepto.min.js" type="text/javascript"></script>
<script src="[Your_Scripts_Path]/dataview.min.js" type="text/javascript"></script>
<script src="[Your_Scripts_Path]/globalize.min.js" type="text/javascript"></script>
<script src="[Your_Scripts_Path]/formatter.min.js" type="text/javascript"></script>
<script src="[Your_Scripts_Path]/functions.min.js" type="text/javascript"></script>
<script src="[Your_Scripts_Path]/gridLayoutEngine.min.js" type="text/javascript"></script>
```
    </li>

    <li>Add the CSS files to customize the appearance. Use the "<strong>spreadgrid.css</strong>" file for the default appearance.<br />
        <br />

       

    <li>Implement the initialization code. This example initializes the Spread.Views&nbsp;control in a DOM (Document Object Model)&nbsp;element with an id of
    "<strong>grid1</strong>".<br />
        <br />

        

    <li>Create the DOM element that is the target of the Spread.Views control.<br />
        <br />

       
   

<p>Refer to the following topics for more information about using Spread.Views:</p>

<ul>
    <li><a href="DefiningBasicColumns.html" data-auto-update-caption="true">Defining Basic Columns</a></li>

    <li><a href="SelectingRows.html" data-auto-update-caption="true">Allowing Selection</a></li>

    <li><a href="AllowingScrollinControl.html" data-auto-update-caption="true">Allowing Scrolling using Buffered Rendering</a></li>

    <li><a href="WorkingwithColumns.html" data-auto-update-caption="true">Working with Columns</a></li>
</ul>