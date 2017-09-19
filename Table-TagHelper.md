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
<table generic items="@Model">

</table>
```

This will generate table according your view model's properties.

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

<strong>(Use json format string)</strong></td>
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
<strong>note: these attribute is changed your tag symbol to these attributes: attrs-tag,content-tag,attrs-tag-from-model,content-tag-from-model,it's not recommended to change it.</strong>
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

