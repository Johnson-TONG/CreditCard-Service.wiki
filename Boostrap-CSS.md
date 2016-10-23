[[Boostrap in MVC]]
<h3>Bootstrap Tabs and Pills</h3>
If you want to create a horizontal <b>menu</b> , add the <b>.list-inline</b> class to ``<ul>``
``<div class="container">``<br />
  ``<h3>Inline List</h3>``<br >
  ``<ul class="``<b>list-inline</b>``">``<br >
        ``<li><a href="#">Home</a></li>``<br >
        ``<li><a href="#">Menu 1</a></li>``<br >
        ``<li><a href="#">Menu 2</a></li>``<br >
        ``<li><a href="#">Menu 3</a></li>``<br >
  ``</ul>``<br >
``</div>``<br >
<h3>Tabs</h3>
Tabs are created with ``<ul class="``<b>nav nav-tabs</b>``">:``

<b>Tip</b>: Also mark the current page with ``<li class="active">``<br />
`<ul class="`<b>nav nav-tabs</b>`">`<br >
  `<li class="`<b>active<b/>`"><a href="#">Home</a></li>`<br >
  `<li><a href="#">Menu 1</a></li>`<br >
  `<li><a href="#">Menu 2</a></li>`<br >
  `<li><a href="#">Menu 3</a></li>`<br >
`</ul>`<br >
<h3>Tabs With Dropdown Menu</h3>
`<ul class="nav nav-tabs">`<br />
  `<li class="active"><a href="#">Home</a></li>`<br />
  `<li class="dropdown">`<br />
    `<a class="dropdown-toggle" data-toggle="dropdown" href="#">Menu 1`<br />
    `<span class="caret"></span></a>`<br />
    `<ul class="dropdown-menu">`<br />
      `<li><a href="#">Submenu 1-1</a></li>`<br />
      `<li><a href="#">Submenu 1-2</a></li>`<br />
      `<li><a href="#">Submenu 1-3</a></li> `<br />
    `</ul>`<br />
  `</li>`<br />
  `<li><a href="#">Menu 2</a></li>`<br />
  `<li><a href="#">Menu 3</a></li>`<br />
`</ul>`<br />
<h3>Pill Menu</h3>
[[https://github.com/Johnson-TONG/CreditCard-Service/blob/master/WikiImages/PillMenu.PNG|alt=Pill Menu]]

Pills Menu are created with `<ul class="nav nav-pills">`. Also mark the current page with `<li class="active">`<br />

``<ul class="nav nav-pills">``<br />
  ``<li class="active"><a href="#">Home</a></li>``<br />
  ``<li><a href="#">Menu 1</a></li>``<br />
  ``<li><a href="#">Menu 2</a></li>``<br />
  ``<li><a href="#">Menu 3</a></li>``<br />
``</ul>``<br />

Pills can also be displayed vertically. Just add the<b> .nav-stacked class</b>:

``<ul class="nav nav-pills nav-stacked">``<br />