- [HTML structure](#html-structure)
- [Variables](#variables)
- [Customisation](#customisation)
- [Classes](#classes)
- [Mixins](#mixins)

# HTML structure

BulletProof structure based on [https://buttons.cm/](https://buttons.cm/)

``` html
<div class="btn btn-default">
	<!--[if mso]>
	<v:roundrect btnvlm xmlns:v="urn:schemas-microsoft-com:vml"
				 xmlns:w="urn:schemas-microsoft-com:office:word" class="btn btn-default"
				 href="#" collorfill="#CCCCCC">
		<w:anchorlock/>
		<center>
			btn-default
		</center>
	</v:roundrect><![endif]-->
	<a href="#">
		btn-default
	</a>
</div>
```

**NOTE:** We thoughtfully add `btnvml` attribute on the `v` element because this element is hard to target is in css, `[btnvml]{...}` is much easier.

**ATTENTION**    
The `v:*` elements can not be fully customized via the CSS, you have to add some attributes on it to configure:
- background color
- border color
- border width
- border radius

[These attributes](https://github.com/alekart/grunt-marker#vml-roundrect-atributes) are specific to the Microsoft's VML elements

# Variables

*bootstrap/_varables.scss*

We can define the default buttons sizes with variables without writing any css rules

```scss
$btn-default-width: 			200px;
$btn-default-height: 			40px;

$btn-padding-vertical: 			5px;
$btn-padding-horizontal:		10px;

$btn-font-weight:            	normal;
$btn-font-size:             	15px;

$btn-default-color:          	$text-color;
$btn-default-bg:             	#CCC;

$btn-border-radius-base:     	4px;
$btn-border-radius-large:    	6px;
$btn-border-radius-small:    	2px;
```

# Customisation

As in the famous css framework we will prefix our classes with `btn-` to define a variant button and    
instead of rewriting the whole code we will use the predefined [Mixins](#Mixins).

**NOTE: In all cases if we change the color of the background or the border, we have to add the corresponding attrtibutes on the `v:` element.**

## Different background color

Let's create a red button with default text color (white). We will call this button **danger** and create a specific class `.btn-danger` to replace .btn-default on the HTML element:

`<div class="btn btn-danger">...`

```scss
.btn-danger {
	@include button-variant($btn-default-color, red); // or #FF0000
}
```
And add `colorfill="#FF0000"` attribute on the `v:roundrect` element

## Different size
Ok, now we need the same button than .btn-default button but BIGGER.    
Let's create the specific class `.btn-lg` that we will add to our element beside the .btn-default class: 

`<div class="btn btn-default btn-lg">...`
 
```scss
.btn-lg {
	@include button-size(300px, 50px, 15px, 15px, 20px, $btn-border-radius-base);
}
```

## Different font
Now we want all buttons to use a different font from the rest of the content. There's no variable ( :( ) for that so we need to overwrite the font-family rule for all buttons. 
It's pretty simple, all we need is just overwrite the rules in our theme css (the file we use to style our mail).

```scss
.btn {
	a,
	center {
		font-family: "Comic Sans MS", sans-serif; // troll
	}
}
```

But, we want only the danger button that we have created previously to be in different font.
Okay, let's edit our previous code and combine it with [what we have seen just before](#different-font):

```scss 
.btn-danger {
	@include button-variant($btn-default-color, red); // or #FF0000
	a,
	center {
		font-family: "Comic Sans MS", sans-serif; // troll, seriously this font must die...
	}
}
```

## Unique BIG RED button

YEAH, lets make something unique. We can combine the mixins and CSS to create a completely different button with border:

```scss
.btn-absolutely-dangerous {
	@include button-size(300px, 50px, 15px, 15px, 24px, $btn-border-radius-base);
	@include button-variant($btn-default-color, red);
	
	a,
	center {
		font-family: "Comic Sans MS", sans-serif; // troll, seriously this font must die...
	}
	a {
		border: 3px solid blue;
	}
}
```
And don't forget the `colorfill="#FF0000"`, `strokecolor="blue"` and `strokeweight=3pt` attributes :)

# Classes

*bootstrap/_buttons.scss*

## .btn
The base class, applied on the button "container" (div) without styling it.
The styling is made on the element inside the "container":

- height
- width
- font: size, color, weight
- text-align
- **NO** background


```scss
.btn {
	@include button-size($btn-default-width, $btn-default-height, $btn-padding-vertical, $btn-padding-horizontal, $btn-font-size, $btn-border-radius-base);

	[btnvml] {
		v-text-anchor: middle;
	}
	center {
		font-family: $font-family;
		font-weight: $btn-font-weight;
	}
	a {
		display: inline-block;
		color: $btn-default-color;
		font-family: $font-family;
		font-weight: $btn-font-weight;
		text-align: center;
		text-decoration: none;
		-webkit-text-size-adjust: none;
		mso-hide: all;
	}
}
```

## .btn-*

As in the famous css framework we will use a class prefixed with `btn` to customise our buttons.

There is already several classes available:
- .btn-default
- .btn-primary
- .btn-link

Read [Customisation](#Customisation) for more information about how to create a variant button quickly.


# Mixins

*bootstrap/mixins/_buttons.scss*

## Button size

```scss
 @mixin button-size($width, $height, $padding-vertical, $padding-horizontal, $font-size, $border-radius) {
	[btnvml] {
		height: $height;
		width: $width;
	}

	center {
		font-size: $font-size;
	}

	a {
		//height: $height;
		width: $width;
		padding: $padding-vertical $padding-horizontal;
		border-radius: $border-radius;
		font-size: $font-size;
		line-height: $height;
	}
}
```

## Button variant

```scss
@mixin button-variant($color, $background) {
	center {
		color: $color;
	}
	a {
		color: $color;
		background-color: $background;
	}
}
```