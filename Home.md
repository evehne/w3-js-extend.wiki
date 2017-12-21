Reference
-----------

### <i class="icon-folder-open"></i> **rtl/**

#### <i class="icon-file"></i> w3.rtl.**common**.js
> ##### **.isObject(** *{ *var }* **)**
> return true if *var is an object else, false.
> ```js 
> var e = w3.get('.something li');
> w3.isObject( e ) ? 'is an object' : 'is other thing';
> ```
>
> ##### **.isArray(** *{ *var }* **)**
> return true if *var is an array else, false.
> ```js 
> var e = w3.get('.something li');
> w3.isArray( e ) ? 'is an array' : 'is other thing';
> ```
>
> ##### **.exec(** *{ object | array of object }*, *{ function }* **)**
> execute function on object or array of object.
> ```js 
> var e = w3.get('.something li');
> w3.exec( e , function(){ w3.addClass(this, 'color-red') });
> ```
>
> ##### **.get(** *{ 'selector' }* **)**
> return object or array of object.
> ```js 
> var e = w3.get('.something li');
> console.log( 
>  'is an object : ' + 
>    (w3.isObject( e )?'yes':'no') + 
>  ', is an array : ' + 
>    (w3.isArray( e )?'yes':'no') 
>  );
> ```
>
> ##### **.delay(** *{ milliseconds }*, *{ function }* **)**
> execute function after delay.
> ```js 
> var e = w3.get('.something li');
> w3.exec( e , function(){ w3.addClass(this, 'color-red') });
> ```
>
> ##### **.sleep(** *{ milliseconds }* **)**
> in async function, use this to make a pause.
> ```js 
> async function myF()
> {
>   thingy = something();
>   await w3.sleep(3000); // wait 3 seconds
>   something(thingy);
>   await w3.sleep(1000); // wait 1 seconds
>   return thingy;
> }
> ```
>
 
#### <i class="icon-file"></i> w3.rtl.**attribute**.js
> ##### **.getAttr(** *{ 'selector' | object }*, *{ attribute name }* **)**
> return attribute (single string or array of string) value of target.
> ```js 
> var state = w3.getAttr('#mainmenu', 'state');
> var links = w3.getAttr('#mainmenu a', 'href');
> ```
>
> ##### **.setAttr(** *{ 'selector' | object }*, *{ attribute name }*, *{ value }* **)**
> set (or add) attribute value of target.
> ```js 
> w3.setAttr('#mainmenu', 'state', 'open');
> w3.setAttr('a[href]', 'rel', 'noreferer');
> ```
>
> ##### **.removeAttr(** *{ 'selector' | object }*, *{  }* **)**
> remove attribute from target.
> ```js 
> w3.removeAttr('body *', 'style');
> ```
>
> ##### *.getAttrElements( *{  }*, *{  }* )*
> ##### *.getAttrElement( *{  }*, *{  }* )*
> ##### *.setAttrElements( *{  }*, *{  }* )*
> ##### *.setAttrElement( *{  }*, *{  }* )*
> ##### *.removeAttrElements( *{  }*, *{  }* )*
> ##### *.removeAttrElement( *{  }*, *{  }* )*

#### <i class="icon-file"></i> w3.rtl.**events**.js
> ##### .on( *{ selector or object }*, *{ event name }*, *{ function }* )
> add "event name" event listener on object(s).
> ```js 
> w3.on('#mainmenu a', On.mouse.click, doSomething);
> ```
>
> ##### .removeEvent( *{ selector | object }*, *{ event name }*, *{ function }* )
> reomve event listener from object(s).
> ```js 
> w3.removeEvent('#mainmenu a', On.mouse.click, doSometing);
> ```
>
> ##### On *(consts)*
> .
> ```js 
> bloody crappy useless const.
> ```
>
> ##### *.onElements( *{  }*, *{  }* )*
> ##### *.onElement( *{  }*, *{  }* )*
> ##### *.removeEventElements( *{  }*, *{  }* )*
> ##### *.removeEventElement( *{  }*, *{  }* )*

--------
### <i class="icon-folder-open"></i> **components/**

#### <i class="icon-file"></i> w3.compo.**mainmenu**.js

> #### **.mainmenu** {object}
>> ##### **.close()**
>> ##### **.init()**
>> ##### **.open()**
>> ##### **.toggle()**
>> ##### **[ui-main-sidebar]**
>> ##### **[ui-main-sidebar-overlay]**
>> ##### **[ui-main-sidebar-toggle]**
>> ##### **[ui-main-sidebar-open]**
>> ##### **[ui-main-sidebar-close]**
