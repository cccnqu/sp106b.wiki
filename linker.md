# 主題：連結器

* [Chapter 4. GNU Compiler Collection](http://www.study-area.org/cyril/opentools/opentools/gcc.html)
  * [gcc與Obj檔，動態連結與ELF檔](http://www.study-area.org/cyril/opentools/opentools/x909.html)
  * 摘要： 一個obj檔有兩個重要的時期， 一個是正在連結(link)的時候，也就是躺在硬碟時的樣子。 一個是正在執行(execute)的時候，也就是躺在記憶體時的樣子。 我們常講的ld linker其實是叫link editor， 最後編譯的一道手續ld 把該有的資訊寫進可執行檔。 如果是static link那麼就會去找出libxxx.a的函式庫檔， 把想要的程式碼片段拷貝一份進可執行檔並且做relocation後， 把跳來跳去的參照寫進可執行檔， 這個檔就可以執行。