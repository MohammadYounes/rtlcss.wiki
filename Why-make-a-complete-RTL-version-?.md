### Isn't it better to have a smaller RTL version containing only the set of flipped CSS rules ? 

It might be, but it will not work in all situations! 

## Example

Assume we want to RTL the following document:

**HTML**
```HTML
<div>
    Title
    <img width="40" 
    src="http://upload.wikimedia.org/wikipedia/commons/6/6a/Light_bulb_icon_tips.svg">
    <hr>
    <br>
      Contents Contents Contents 
      Contents Contents Contents 
      Contents Contents Contents 
      Contents Contents Contents 
      Contents Contents Contents 
      Contents Contents Contents 
</div>    
```

**CSS**
```CSS
hr {
 margin:10px;
}
img {
    float:right;
    clear:both;
}
div {
    border:solid 10px gray;
    width:200px;
    height:200px;
    padding:2px;
}
div hr {
    margin-right:40px;
}
```

[[jsfiddle](http://jsfiddle.net/LFJCg/)]

![sample 1](https://cloud.githubusercontent.com/assets/4712046/2982787/9969d0ec-dc19-11e3-8772-7861dac3406f.png)


Flipping the above using a subset of RTL overrides is straight forward:

**Override CSS**
```CSS
/*override*/
body {
    direction:rtl;
}
img {
    float:left;
}
div hr {
    margin-left:40px;   
}
```

[[jsfiddle](http://jsfiddle.net/LFJCg/1)]

![sample 2](https://cloud.githubusercontent.com/assets/4712046/2982788/9969faa4-dc19-11e3-8977-efbfbfc3fcba.png)

As you may have noticed, the above solution does not address resetting the right margin value of the `hr` element! Which may lead to inconsistencies in your RTL version. 

You might say, why not to reset the `margin-right` declaration?

**Override CSS with RESET**
```CSS
div hr {
    margin-left:40px;   
    margin-right:0 /*or inherit*/;
}
```
[[jsfiddle](http://jsfiddle.net/LFJCg/2)]

![sample 3](https://cloud.githubusercontent.com/assets/4712046/2982789/996aef54-dc19-11e3-87ef-08b2bf749bc3.png)

Still inconsistent with the LTR version, as the value should be `10px` (cascaded by the `HR` CSS rule).

**Override CSS with fixed RESET**
```CSS
div hr {
    margin-left:40px;   
    margin-right:10px;
}
```

[[jsfiddle](http://jsfiddle.net/LFJCg/3)]

![sample 4](https://cloud.githubusercontent.com/assets/4712046/2982786/9967c900-dc19-11e3-8014-96b6868a256f.png)

Which is an exact mirror of the original LTR version:

![sample 1](https://cloud.githubusercontent.com/assets/4712046/2982787/9969d0ec-dc19-11e3-8772-7861dac3406f.png)


### Conclusion

Unless you can figure out the computed style, a subset of RTL overrides approach will fail.