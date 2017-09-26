# Table TagHelper

## How to use

import 

``` html
@addTagHelper GenericTagHelper.*,GenericTagHelper
```
to your view  <strong>_ViewImports.cshtml </strong>

use generic attribute in your table and give items data with your view model

for example:

``` html
<table generic items="@Model.JsonItems">

</table>
```

This will generate table and panel,panel-head,panel-body div tag in your view:

```html
<div> -->panel
 <div></div> --> panel-head
 <div></div> --> panel-body
 <table>
 </table>
</div>
```
And you want to add bootstrap style class to panel div,heading and body content,you can use attrs-tag and content-tag:

```html
<table generic items="@Model"
       class="panel panel-primary"
       attrs-tag="{
          panel_head:{class:'panel-heading'},
          panel_body:{class:'panel-body'}
       }"
       content-tag:{
         panel_head:'table panel heading'
         panel_body:'table panel body'
       }"
</table>

```

if you don't want the panel with your table you can use disable properties

```html
<table generic items="@Model"
       disable-panel="true"
       disable-panel-head="true"
       disable-panel-body="true"
</table>
```

This will not generate div to your table,so you can add any attributes to your table directly:

```html
<table generic items="@Model"
       disable-panel="true"
       disable-panel-head="true"
       disable-panel-body="true"
       class="table table-primary"
</table>
```

## Table TagHelper properties

<table>
 <thead>
  <tr>
   <td><strong>Properties</strong></td>
   <td><strong>Description</strong></td>
  </tr>
 </thead>
 <tbody>

  <tr>
   <td>no-items-message<strong>

(Use html string)</strong></td>
   <td>This attribute show message when items is 0 or null</td>
  </tr>

  <tr>
   <td>items<strong>

(Use json format string)</strong></td>
   <td>This attribute will generate data to your table according your json format string.See more detail <a href="#item-tag-format">item json format section</a></td>
  </tr>

 <tr>
   <td>current-page<strong>

(Use int type)</strong></td>
   <td>This attribute is used with your pagination,give your current page number from your view model.<strong>(Note:
 Table taghelper doesn't implement pagination.you have write it by yourself or use my another taghelper library <a href="https://github.com/HouseAlwaysWin/PaginationTaghelper">PaginationTaghelper</a>)</strong>
   </td>
  </tr>

 <tr>
   <td>item-per-page<strong>

(Use int type)</strong></td>
   <td>This attribute is used with your pagination,give your per-page number from your view model.<strong>(Note:
 Table taghelper doesn't implement pagination.you have write it by yourself or use my another taghelper library <a href="https://github.com/HouseAlwaysWin/PaginationTaghelper">PaginationTaghelper</a>)</strong>
   </td>
  </tr>

 <tr>
   <td>current-page<strong>

(Use int type)</strong></td>
   <td>This attribute is used with your pagination,give your current page number from your view model.<strong>(Note:
 Table taghelper doesn't implement pagination.you have write it by yourself or use my another taghelper library <a href="https://github.com/HouseAlwaysWin/PaginationTaghelper">PaginationTaghelper</a>)</strong>
   </td>
  </tr>

  <tr>
   <td>attrs-tag<strong>

(Use json format string)</strong></td>
   <td>This tag is used for change your form's attributes,and it attribute will apply all same type of tag from your form,for more detail see <a href="#attrs-tag-format">attribute json format section</a> </td>
  </tr>

  <tr>
   <td>content-tag<strong>

(Use json format string)</strong></td>
   <td>This tag is used for change your form's tag content.for more detail see <a href="#content-tag-format">content json format section</a>.</td>
  </tr>

  <tr>
   <td>table-sort-data

<strong>(Use json format string)</strong></td>
   <td>This attribute is used for sorting your column's data.See more detail in <a href="#sort-tag-format">Sort Data format string section</a></td>
  </tr>

  <tr>
   <td>table-cols-numbers

<strong>(Use json format string)</strong></td>
   <td>This attribute show how many number of your table.</td>
  </tr>

  <tr>
   <td>table-head-datas

<strong>(Use json format string)</strong></td>
   <td>This attribute show your table column's head title.See more detail in <a href="head-data-tag-format">table head datas format string</a></td>
  </tr>

  <tr>
   <td>show-index-title

<strong>(Use boolean type)</strong></td>
   <td>This attribute give your table whether or not show index list in your table</td>
  </tr>

  <tr>
   <td>table-index-title

<strong>(Use html string)</strong></td>
   <td>This attribute is your index title's name</td>
  </tr>

  <tr>
   <td>table-primary-key

<strong>(Use string)</strong></td>
   <td>This attribute is your primary-key property from your model. See more detail in <a href="#attrs-tag-format">attrs-tag format string section</a></td>
  </tr>

  <tr>
   <td>diable-panel

<strong>(Use boolean type)</strong></td>
   <td>This attribute give your table whether or not show panel.</td>
  </tr>

  <tr>
   <td>diable-panel-head

<strong>(Use boolean type)</strong></td>
   <td>This attribute give your table whether or not show panel.</td>
  </tr>

  <tr>
   <td>diable-panel-body

<strong>(Use boolean type)</strong></td>
   <td>This attribute give your table whether or not show panel-body.</td>
  </tr>
 </tbody>
</table>



<h1 id="tag-symbol-attrs">Tag Symbol attributes</h1>
<strong>note: these attributes are changed your tag symbol to these attributes: attrs-tag,content-tag,it's not recommended to change it.</strong>
<table>

 <thead>
  <tr>
   <td><strong>Properties</strong></td>
   <td><strong>Description</strong></td>
  </tr>
 </thead>

 <tbody>
  <tr>
   <td>tag-table</td>
   <td>Change table tag symbol,default is <strong>table</strong></td>
  </tr>

  <tr>
   <td>tag-table-title</td>
   <td>Change table-title tag symbol,default is <strong>title</strong></td>
  </tr>

  <tr>
   <td>tag-table-head</td>
   <td>Change thead tag symbol,default is <strong>thead</strong></td>
  </tr>

  <tr>
   <td>tag-table-thead-row</td>
   <td>Change thead's tr tag symbol,default is <strong>thead_row</strong></td>
  </tr>

  <tr>
   <td>tag-table-head-index</td>
   <td>Change index head tag symbol,default is <strong>thead_index</strong></td>
  </tr>

  <tr>
   <td>tag-table-body</td>
   <td>Change tbody tag symbol,default is <strong>tbody</strong></td>
  </tr>

  <tr>
   <td>tag-table-body-row</td>
   <td>Change tbody's tr tag symbol,default is <strong>tbody_row</strong></td>
  </tr>

  <tr>
   <td>tag-table-body-td</td>
   <td>Change tbody's td tag symbol,default is <strong>td</strong></td>
  </tr>

  <tr>
   <td>tag-table-body-td-row</td>
   <td>Change specific number of row's td tag symbol,default is <strong>td_row_your row number)</strong></td>
  </tr>

  <tr>
   <td>tag-table-body-td-col</td>
   <td>Change specific number of col's td tag symbol,default is <strong>td_col_your col number</strong></td>
  </tr>

  <tr>
   <td>tag-table-td-index</td>
   <td>Change index's td tag symbol,default is <strong>td_index_your row number</strong>or<strong>td_index</strong></td>
  </tr>

 <tr>
   <td>tag-table-body-td-o</td>
   <td>Change tbody's td tag symbol,o mean it override content,default is <strong>td_o</strong></td>
  </tr>

  <tr>
   <td>tag-table-body-td-row-o</td>
   <td>Change specific number of row's td tag symbol,o mean it override content,default is <strong>td_row_o_your row number)</strong></td>
  </tr>

  <tr>
   <td>tag-table-body-td-col-o</td>
   <td>Change specific number of col's td tag symbol,o mean it override content,default is <strong>td_col_o_your col number</strong></td>
  </tr>

  <tr>
   <td>tag-table-td-index-o</td>
   <td>Change index's td tag symbol,o mean it override content,default is <strong>td_index_o_your row number</strong>or<strong>td_index</strong></td>
  </tr>

  <tr>
   <td>tag-radio-label</td>
   <td>Change radio button label tag symbol,default is <strong>radio_label</strong></td>
  </tr>

  <tr>
   <td>tag-table-panel-head</td>
   <td>Change panel-head tag symbol,default is <strong>panel_head</strong></td>
  </tr>

  <tr>
   <td>tag-table-panel-body</td>
   <td>Change panel-body tag symbol,default is <strong>panel_body</strong></td>
  </tr>

  <tr>
   <td>tag-table-panel-head-o</td>
   <td>Change panel-head tag symbol,o mean it override content,default is <strong>panel_head_o</strong></td>
  </tr>

  <tr>
   <td>tag-table-panel-body-o</td>
   <td>Change panel-body tag symbol,o mean it override content,default is <strong>panel_body_o</strong></td>
  </tr>
 </tbody>

</table>

<h1 id="item-tag-format">item format string </h1>

Give json format string to attribute's content, like this:

```json
 items="[{id:'1',Name:'Stark',Gender:'male'},
         {id:'2',Name:'Sansa',Gender:'female'}]"
```

or You can serialize your data in your controller.

<h1 id="attrs-tag-format">Attribute format string </h1>

The attrs-tag json format is:

```json
attrs-tag="{
 tag symbol:{ attribute:'attribute's content'}
}"
```

<h2 id="attrs-tag-example">For Example:</h2>

Your table is like this:

```html
<div generic="" class="panel panel-primary">
 <div class="panel-heading" style="">Customer</div>
 <table class="table table-primary">
  <thead style="color:blue">
   <tr><th>index</th>
   <th>Id</th>
   <th>Name</th>
   <th>Gender</th>
  </tr>
  </thead>
  <tbody>
   <tr>
    <td>1</td>
    <td>Jon Snow</td>
    <td>male</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Sansa Stark</td>
    <td>female</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Ned Stark</td>
    <td>male</td>
  </tr>
 </tbody>
</table>
</div>
```
And you want to change first row to red color,second column to blue color,third row and second column data to pink:

```json
 attrs-tag="{
          td_row_1:{style:'color:red;'},
          td_col_2:{style:'color:blue;'},
          td_3_2:{style:'color:pink;'}
       }"
```

The td format is like this 

```json
td_row_ + your row
td_col_ + your column
td_ + your row +_+ your column
```

You can add "*" to show your current primary key value in your row data like this:

```json
 td_row_1:{id:'id*'},
 td_col_2:{id:'id*'},
 td_3_2:{class:'class*'}
```
This will show your primary key with your attribute tags,like id+primary key or class+primary key.

<h1 id="content-tag-format">Attribute format string </h1>

The content-tag json format is:

```json
attrs-tag="{
 tag symbol: 'html string'
}"
```

The main json format rules are as same as attrs-tag <a href="#attrs-tag-example">See Example</a>

<h1 id="sort-tag-format">Table sort data json format string</h1>

Sort data  json string format :

```json
  table-sort-data="[your data list]"
```

<h2>For Example:</h2>

Your default data list's sequence is "Id, Name Gender"
and you want to sort it to Name,Gender,Id:

```html
table-sort-data="['Name','Gender','Id']"
```

or you want to only show Name and Gender:

```html
table-sort-data="['Name','Gender']"
```

<h1 id="head-tag-format">Table head data list json format string</h1>

This json format is like this:

```json
     table-head-data="[your data list]"
```

example is as same as table-sort-data.<a href="#sort-tag-format">See Example</a>
