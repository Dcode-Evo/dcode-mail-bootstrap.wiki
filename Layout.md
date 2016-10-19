# Base structure of an email

```html
<table class="body">
	<tr>
		<td id="content-wrapper" a`lign="center">
			<table id="content" class="container">
				<tr>
					<td id="content-inner">
						Email content goes here
					</td>
				</tr>
			</table>
		</td>
	</tr>
</table>
```
---
- [.body](#body)
- [#content-wrapper](#content-wrapper)
- [#content](#content)
- [.container](#container)
- [.content-inner](#content-inner)

---

## .body
This table allows you to define the background color of the whole space around the email. It takes 100% widht of the mail client view (if possible). 

### #content-wrapper

The main email container, should not be modified. Centers the email body and resets margins/paddings around the email body.

```css
#content-wrapper {
	margin: 0;
	padding: 0;
	vertical-align: top;
}
```

## #content

This is the **email body** canvas with fixed width (`$layout-width` variable) applied by the `.container` class.
You can define the background color on this table to set the email background.

## .container

This class is the basic class to set block outside of the `#content` table size to the `$layout-width`.

```html 
...
<td id="content-wrapper" align="center">
	<div id="header" class="container">
		...
	</div>
	<table id="content" class="container">
		...
	</table>
</td>
...
```

## .content-inner
Defines basic styles for the text
```css
.content-inner {
	text-align: left;
	font-family: $font-family;
	font-size: $font-size-base;
}
```