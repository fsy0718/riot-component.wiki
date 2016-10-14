riot-popver组件源文件由`riot-popver.tag`,`riot-popver.css`,`riot-popver.js`三个文件组成，其中scss与js文件完全可以更换成其它css预编译文件及js预编译文件
```html
//riot-popver.tag
<riot-popver>
   <!-- inject:css -->
   <style scoped>
   </style>
   <!-- endinject -->
   <!-- inject:js -->
   <script>
   </script>
   <!-- endject -->
</riot-popver>
```

```javascript
//riot-popver.js
const tag = this;
// do something in here
```

```css
//riot-popver.css
:scope{
  font-size: 12px;
}
```

1. css用:scope做顶层选择器的原因
  `riot-popver.css`需要用:scope做顶层选择器，原因如下

  - 用`[data-is="riot-popver"]`做顶层选择器时，不能满足下面使用方法:

    ```html
      <riot-popver></riot-popver>
      <script>
        riot.mount('riot-popver')
      </script>
      <!--   生成的dom为riot-popver -->
    ```

  - 用`riot-popver`做顶层选择器，不能满足下面使用方法

    ```html
      <div class="riot-popver"></div>
      <script>
        riot.mount(document.querySelector('riot-popver'), 'riot-popver')
      </script>
      <!-- 生成的dom为 <div [data-is="riot-popver"]></div> -->
    ```
  - 用scope可以由框架提供scope功能，不管版本怎么变化，都不会产生问题

2. tag文件中inject注释说明
  tag中的inject是为[gulp-inject](https://www.npmjs.com/package/gulp-inject)准备的，可以将编译好的css及js注入到tag文件中，配置参考[gulp/tasks/riot.js](https://github.com/fsy0718/riot-component/blob/master/gulp/tasks/riot.js)
  
3. 通过gulp处理之后的tag文件
  
  ```html
  //riot-popver.tag
  <riot-popver>
    <style scoped>
      :scope{font-size:12px}
    </style>
    <script>
      const tag = this;
      // do something in here
    </script>
  </riot-popver>
  ```
4. 通过将tag分成上述三个独立文件，可以将css、js文件转换成维护性更高的scss postcss less 及coffee typescript等源文件，又可合并成符合riot的tag标准文件



