This class is defined in fonthandle.hpp.

## Public member functions

- [create](#create)
- [metrics](#metrics)
- [text_extents](#text_extents)
- [text_to_shape](#text_to_shape)

### create

```c++
static std::shared_ptr<FontHandle>
create(std::string &family,
        bool bold,
        bool italic,
        bool underline,
        bool strikeout,
        int size,
        double xscale = 1.,
        double yscale = 1.,
        double hspace = 0.);
```
Create class FontHandle object.  
If failed, it will return nullptr.  
This function may **throw std::invalid_argument**.  
- family: the font family.  
- bold: If true, font has bold weight.  
- italic: If true, font has italic style.  
- underline: If true, font has underline decoration.  
- strikeout: If true, font has strikeout decoration.  
- size: the font size.  
- xscale & yscale: can define horizontal & vertical scale.  
- hspace: can define intercharacter space.  

### metrics

```c++
std::map<std::string, double> metrics();
```
Returns font metrics as map with followings fields:  
ascent: font ascent  
descent: font descent  
internal_leading: font internal leading  
external_leading: font external leading  
height: font maximal height  
If failed, **it will return an empty map**.  

### text_extents

```c++
std::map<std::string, double> text_extents(std::string &text);
```
Returns extents of text with given font as map with followings fields:  
width: text width  
height: text height  
If failed, **it will return an empty map**.  

### text_to_shape

```c++
std::string text_to_shape(std::string &text);
```
Converts text with given font to an ASS shape.  
This function may **throw std::invalid_argument**.  
If failed, **it will return an empty string**.  