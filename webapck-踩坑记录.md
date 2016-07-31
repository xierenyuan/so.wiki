# css sass 等 编译报如下错  
> 错误      代码：                   
 
1. css
<pre>
  ERROR in ./src/lib/ionic/css/ionic.css
Module build failed: CssSyntaxError: /Users/xierenhong/work/so/src/lib/ionic/css/ionic.css:5:1: Unknown word
    at Input.error (/Users/xierenhong/work/so/node_modules/postcss/lib/input.js:120:22)
    at Parser.unknownWord (/Users/xierenhong/work/so/node_modules/postcss/lib/parser.js:457:26)
    at Parser.word (/Users/xierenhong/work/so/node_modules/postcss/lib/parser.js:174:14)
    at Parser.loop (/Users/xierenhong/work/so/node_modules/postcss/lib/parser.js:60:26)
    at parse (/Users/xierenhong/work/so/node_modules/postcss/lib/parse.js:25:12)
    at new LazyResult (/Users/xierenhong/work/so/node_modules/postcss/lib/lazy-result.js:80:24)
    at Processor.process (/Users/xierenhong/work/so/node_modules/postcss/lib/processor.js:200:12)
    at Object.module.exports (/Users/xierenhong/work/so/node_modules/autoprefixer-loader/index.js:54:41)
 @ ./src/components/index.js 7:0-37
</pre>

2. scss   
<pre>
  ERROR in ./~/css-loader!./~/sass-loader!./~/style-loader!./~/css-loader!./~/sass-loader?          sourceMap!./~/autoprefixer-loader!./src/lib/t.scss
  Module build failed:
//@charset "UTF-8";
^
      Invalid CSS after "...load the styles": expected 1 selector or at-rule, was "var content = requi"
      in /Users/xierenhong/work/so/src/lib/t.scss (line 1, column 1)
 @ ./src/lib/t.scss 4:14-304
ERROR in ./src/lib/t.scss   

</pre>

> 这是因为loader 重复引入 呢     
> 如下情况：    
1. 在js 中 使用了require 引用style!css!xx.css webpack config 中以配置了相同的loader         
2. 有公用的base 在base 中写了loader 在  dev 活prod 中 写了loader 并且没有merge 成功的>情况 以会报以上错位   

😢😢😢**/(ㄒoㄒ)/~~苦逼的教训 试了N种方法 搞了 N小时 还熬夜 才知道的 233**   




