The `formatted text` is a string that contains font style, colour and other information for rich text rendering.
The label widget supports the `formatted text`. 

Enable the `Formatted Text` mode.
```C++
label.format(true);
```

# Font Style Attributes
**Bold font**

```C++
label.caption("Hello, <bold>This is a bold text</>");
```
![Bold font](http://nanapro.org/en-us/documentation/widgets/images/label_bold.png)


**Font color**

```C++
label.caption("Hello, <bold color=0xff0000>This is a bold red text</>");
```
![Font color](http://nanapro.org/en-us/documentation/widgets/images/label_bold_red.png)


**Change font family name**

```C++
label.caption("Hello, <bold color=0xff0000 font=\"Consolas\">This is a bold red Consolas text</>");
```
![Change font](http://nanapro.org/en-us/documentation/widgets/images/label_bold_red_consolas.png)


**Change font size**

```C++
label.caption("Hello, <bold color=0xff0000 font=\"Consolas\" size=20>This is a bold red Consolas text in size 20</>");
```

**Reserved words**

The `formatted text` defines some reserved words: _`red`_, _`green`_, _`blue`_, _`white`_ and _`black`_. The reserved words can simplify the `formatted text` and increas readability. 
```C++
label.caption("Click <color=0xff target=\"target id\">here</>");
//vs
label.caption("Click <blue target=\"target id\">here</>");
```

# Operations
**Alignment of Text**
The `Formatted Text` defines the vertical alignment of text. The default alignment of text is baseline-aligned. Nana provides 4 kinds of alignments: _`top`_, _`center`_, _`bottom`_ and _`baseline`_. They are useful tools when display texts with different size in a line.
```C++
label.caption("<size=12 top>top</><size=14 center>center<size=16 bottom>bottom</><size=30>baseline</><size=10>small font by baseline</>");
```
![Alignment](http://nanapro.org/en-us/documentation/widgets/images/label_alignment.png)

**URL Attribute**

```C++
label.caption("Hello, <bold color=0xff0000 font=\"Consolas\" url=\"http://nanapro.org\">This is a bold red Consolas text</>"");
```
Arrow cursor becomes a hand when the cursor moves over the red text. Meanwhile, it calls a web browser to open the URL by clicking the red text. _NOTE: the url only works under Windows_


**Target Attribute**

The target attribute allows user clicking on the specified text, and application can react to the operation.
```C++				
int main()
{
	using nanemspace nana;
	form fm;
	label lab(fm, rectangle{0, 0, 100, 40});
	lab.caption("Click <color=0xff target=\"target id\">here</>");
	lab.format(true);
	lab.add_format_listener([](label::command cmd, const std::string& str)
	{
		if(label::command::click == cmd)
		{
			msgbox mb("target clicked");
			mb<<"the target \""<<str<<"\" is clicked";
			mb();
		}
	});
	
	fm.show();
	exec();
}
```

# Showing an Image

```C++
label.caption("<image=\"file.bmp\"><bold red size=20>Nana C++ Library</>");
```
The image tag has not a close-tag </>. The image is displayed with its orignal size.

**Sizing image**
```C++
label.caption("<image=\"file.bmp\" size=(150,150)><bold red size=20>Nana C++ Library</>");
```
![Size image](http://nanapro.org/en-us/documentation/widgets/images/label_image.png)

_`"size=(150,150)"`_ means that it stretchs the image by the specified size.

In some situations, the image is required to be displayed by a given size but with preserving aspect ratio. By using max_limited/min_limited, it is possible to make it.
_`max_limited`_: stretchs the image with preserving aspect ratio until its one of edge beyongds the specified size.
_`min_limited`_: stretchs the image with preserving aspect ratio until its one of edge is less than the specified size.
```C++
label.caption("<image=\"file.bmp\" size=(150,150) max_limited><bold red size=20>Nana C++ Library</>");
```
![Size image with preserving aspect ratio](http://nanapro.org/en-us/documentation/widgets/images/label_image_maxlimited.png)
