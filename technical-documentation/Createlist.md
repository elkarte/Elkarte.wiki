[**DEVELOPER DOCUMENTATION**](Tech Home) > [**CREATELIST()**](CreateList)
# createList()
The createList() class takes an array of values and produces input and display forms with the supplied data.

## The array that createList() accepts:
* __id__ - __mandatory__, an id to identify the list
* __columns__ - __mandatory__, an associative array of columns, the key of each column must be unique (of course) the value is an array of values:
  * __sort__ - _optional_, an associative array that holds the rules to sort the column, it can contain:
    * __default__ - __mandatory__, the default sorting rule
    * __reverse__ - __mandatory__, the reverse sorting rule
  * __header__ - __mandatory__, an associative array describing the header of the column, it can contain the following indexes:
    * __eval__ - _optional_ (alternative to value), php code that will be passed to the php function eval
    * __value__ - _optional_ (alternative to eval), a value (usually a string) that will be displayed as column header
    * __class__ - _optional_, a css class to use for the header of the column
    * __style__ - _optional_, a css style to use for the header of the column
    * __colspan__ - _optional_, a number that will be used for the colspan attribute of the header; 
  * __data__ - __mandatory__, an associative array that holds the information to display the information, it can contain:
    * __db__ - _optional_ (alternative to db_htmlsafe, sprintf, function, eval, value), the easiest way, a value straight from the database
    * __db_htmlsafe__ - _optional_ (alternative to db, sprintf, function, eval, value), similar to db, but make the value HTML safe
    * __sprintf__' - _optional_ (alternative to db, db_htmlsafe, function, eval, value), uses vsprintf to prepare the value, it must be in the form of an associative array containing:
      * __params__ - __mandatory__, pairs of values: the key holds the string to be used as parameter of vsprintf and the value is a boolean that defines if the key must be html safe or not.
      * __format__ - __mandatory__, the format of the string (the first parameter of vsprintf).
    * __function__ - _optional_ (alternative to db, db_htmlsafe, sprintf, eval, value), a php function that returns the value that should be displayed
    * __eval__ - _optional_ (alternative to db, db_htmlsafe, sprintf, function, value), code that is passed to the php eval function
    * __value__ - _optional_ (alternative to db, db_htmlsafe, sprintf, function, eval), a literal value
    * if none from db, db_htmlsafe, sprintf, function, eval, value is present an empty string will be displayed
  * __comma_format__ - _optional_, boolean if true the value is passed to the function comma_format
  * __timeformat__ - _optional_, boolean if true the value is passed to the function timeformat
  * __class__ - _optional_, a css class to use for the column
  * __style__ - _optional_, a css style to use for the column

* __data_check__ - _optional_ an associative array, the key can be _class_ or _style_, the value is a function that checks the value and return a class or a style to be used at the row (tr) level of the table.
* __items_per_page__ - _optional_ (mandatory if get_count or base_href are present), the number of items to show in each page of the table
* __get_count__ - _optional_ an associative array that allows find the number of elements of the list, it can contain the following parameters:
 * __file__ - _optional_ a file (including path) to include
 * __function__ - __mandatory__, the function that counts the elements and return the value
 * __params__ - _optional_, an array of parameters that will be passed to the function
* __base_href__ - _optional_ (mandatory if items_per_page is present), the href to be user to construct the page index
* __get_items__ - __mandatory__, an associative array that allows find the values of elements of the list, it can contain the following parameters:
  * __file__ - _optional_ a file (including path) to include
  * __function__ - __mandatory__, the function that returns the values of the elements
  * __params__ - _optional_, an array of parameters that will be passed to the function
* __title__ - _optional_, the title of the table
* __start_var_name__ - _optional_, the starting variable name (__not so sure__)
* __default_sort_col__ - _optional_, the default column used to sort the table
* __width__ - _optional_, the width of the table
* __request_vars__ - __optional__, an associative array of values that can be taken from $_REQUEST to define the sorting (__no idea what I'm writing__), it can contain:
  * __sort__ - _optional_, a $_GET variable name that define the column to sort
  * __desc__ - _optional_, a $_GET variable name to define if the column should be sorted ascending or descending
* __form__ - _optional_, an associative array of data to create a form, it can contain:
  * __hidden_fields__ - _optional_, an associative array in the form $key => $value that will be translated in hidden fields where $key will be the name of the field and $value the value (it contains by default the session data).
  * __token__ - _optional_, a token name to be included as hidden field of the form
  * __include_start__ - _optiolnal_, boolean, if true include the starting page as hidden field (requires start_var_name)
  * __include_sort__ - _optional_, booloean, if true add the parameter so that sorting remains the same after submitting
* __no_items_label__ - _optional_, a string to show when there are no items in the list
* __no_items_align__ - _optional_, value for the HTML property align (left, right, center, justify)
* __additional_rows__ - _optional_, an associative array or arrays that can contain HTML elements to be presented in different places on the list (supported positions are: top_of_list, after_title, above_column_headers, below_table_data, bottom_of_list), the position is the index of the associative array, than each array inside a certain position can contain:
  * __value__ - __mandatory__, the HTML that will be inserted in the specified position
  * __class__ - _optional_, the name of a css class to style the element
  * __style__ - _optional_, a css in-line style that will be applied to the element
* __javascript__ - _optional_, raw javascript that will be inserted at the end of the list
* __list_menu__ - _optional_, an associative array that holds all the data to create a menu:
  * __show_on__ - _optional_, where the menu should be created (can be _both_, _top_, _bottom_)
  * __style__ - __mandatory__, can be _button_ or _tabs_
  * __position__ - __mandatory__, the position of the tabs/buttons, it can be _left_ or _right_ (default is left)
  * __links__ - __mandatory__, an array of associative data with the information to create the menu:
    * __is_selected__ - __mandatory__, boolean, true if the menu item is selected
    * __href__ - __mandatory__, the url to be used for the menu
   * __label__ - __mandatory__, the name of the menu