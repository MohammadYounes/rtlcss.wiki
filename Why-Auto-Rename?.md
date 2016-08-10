HTML documents developed for Right-to-Left languages such as Arabic, require setting  document direction to `rtl` , this will cause the browser to render its contents from right to left, which means markup elements will be rendered starting from the right side of the screen.

For example, let's say we want to render a fragment that look like this: `< content >`, Using a UI framework such as [Semantic UI](http://www.semantic-ui.com), we'll be using the frameworks icons to represent the left and right angle brackets:

![ltr](https://f.cloud.github.com/assets/4712046/2056521/2f1a720e-8adf-11e3-9124-8483bb87fe5d.png)

[JSFiddle](http://jsfiddle.net/EyHHJ/1)

As you can see, the `ui icon left angle` was rendered to the **left** of the content, and `ui icon right angle` icon rendered to the **right**.

But if we set the document direction to `rtl` - *keeping the markup intact* - the browser will render the `ui icon left angle` icon to the **right** of the content, and the `ui icon right angle` icon to the **left**:

[![rtl-samemarkup](https://f.cloud.github.com/assets/4712046/2056537/b34bcde8-8adf-11e3-9c8f-63becc144f44.png)](http://jsfiddle.net/2Zuct/)

[JSFiddle](http://jsfiddle.net/768P8/1)

Clearly, this is not the intended result! and for a RTL only page, the markup need to be reveresed, such as:

![rtl-reversedmarkup](https://f.cloud.github.com/assets/4712046/2056564/5d1d5f5c-8ae1-11e3-87cf-86359bad9c1f.png) 

[JSFiddle](http://jsfiddle.net/ZjHeY/1)

Great! But what about bilingual sites, do we need to have separate markup to support both LTR and RTL languages ? 

The answer is **No!** We simply reverse the classes, making the [same markup](http://jsfiddle.net/QN4Nb/2) work for both. 


With [RTLCSS](http://rtlcss.com/) [auto rename](http://rtlcss.com/learn/usage-guide/options/) enabled, any selector having directional keywords but with no directional declarations, such as:

```CSS
i.icon.angle.left:before { content: "\f104"; }
i.icon.angle.right:before { content: "\f105"; }
```
Will be:
```CSS
i.icon.angle.right:before { content: "\f104"; }
i.icon.angle.left:before { content: "\f105"; }
```
> The [auto rename](http://rtlcss.com/learn/usage-guide/options/) option can be enabled globally or at selector level by using [`/*rtl:rename*/`](http://rtlcss.com/learn/usage-guide/control-directives/#rename) directive.

