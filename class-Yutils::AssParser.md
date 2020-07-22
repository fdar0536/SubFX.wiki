This class is defined in assparser.hpp.

## Public member functions

- [create](#create)
- [meta](#meta)
- [styles](#styles)
- [dialogs](#dialogs)
- [extendDialogs](#extendDialogs)
- [dialogIsExtended](#dialogIsExtended)
- [isSylAvailable](#isSylAvailable)
- [isWordAvailable](#isWordAvailable)
- [isCharAvailable](#isCharAvailable)

### create

```c++
static std::shared_ptr<AssParser>
create(const std::string &fileName,
       const std::string &warningOut = "");
```
Create class FontHandle object.  
If failed, it will return nullptr.  
This function may **throw std::invalid_argument**.  
- fileName: ass' file name, **ONLY accept UTF-8 with/without [BOM](https://en.wikipedia.org/wiki/Byte_order_mark#UTF-8)**.
- warningOut: A file name which warning log to write out. If left it empty, warning log will be written to stderr.

### meta

```c++
std::shared_ptr<AssMeta> meta() const;
```
Returns AssMeta object with the following fields:
- wrap_style: text line wrapping mode as number
- scaled_border_and_shadow: borders and shadows should be implicated in script-to-frame scale?
- play_res_x: script horizontal resolution
- play_res_y: script vertical resolution
- colorMatrix: script color matrix

### styles

```c++
std::map<std::string, std::shared_ptr<AssStyle>> styles() const;
```
Returns ASS styles as map. Map keys are style names, values are AssStyle object with the following fields:
- fontname: font face name
- fontsize: font size
- bold: bold weight?
- italic: italic style?
- underline: underline decoration?
- strikeout: strikeout decoration?
- scale_x: horizontal scale in percent
- scale_y: vertical scale in percent
- spacing: intercharacter spacing
- angle: z-axis rotation angle
- border_style: border is an outline box?
- outline: outline width
- shadow: shadow distance right-down
- alignment: object alignment on screen (see keypad)
- margin_l: margin from left screen border
- margin_r: margin from right screen border
- margin_v: margin from vertical screen borders
- encoding: codepage to interpret text

### dialogs

```c++
std::vector<std::shared_ptr<AssDialog>> dialogs() const;
```
Returns AssDialog objects as vector with the following fields:
- comment: dialog is comment?
- layer: dialog layer number
- start_time: dialog start time in milliseconds
- end_time: dialog end time in milliseconds
- style: dialog style name
- actor: dialog actor name
- margin_l: dialog margin to left edge
- margin_r: dialog margin to right
- margin_v: dialog margin to horizontal edges
- effect: dialog effect description
- text: dialog text

### extendDialogs

```c++
void extendDialogs();
```
Add the following fields to AssDialog object:  
- i: dialog index
- duration: dialog duration in milliseconds
- mid_time: dialog mid time in milliseconds
- styleref: reference to dialog related style table
- text_stripped: dialog text without tags
- width: dialog width
- height: dialog height
- ascent: dialog font ascent
- descent: dialog font descent
- internal_leading: dialog font internal leading
- external_leading: dialog font external leading
- left: dialog left position
- center: dialog center position
- right: dialog right position
- x: dialog horizontal position by alignment
- top: dialog top position
- middle: dialog middle position
- bottom: dialog bottom positon
- y: dialog vertical position by alignment
- text_chunked: raw text in tag+text chunks with followings fields:
  - tags: content between brackets {} in front of text
  - text: text after brackets{}
- syls: raw text in syllable chunks with following fields:
  - i: sylable index
  - start_time: sylable start time in milliseconds
  - mid_time: sylable mid time in milliseconds
  - end_time: sylable end time in milliseconds
  - duration: sylable duration in milliseconds
  - tags: sylable tags beside her duration definition
  - text: sylable text
  - prespace: sylable spaces number in front
  - postspace: sylable spaces number behind
  - width: sylable width
  - height: sylable height
  - ascent: sylable font ascent
  - descent: sylable font descent
  - internal_leading: sylable font internal leading
  - external_leading: sylable font external leading
  - left: sylable left position
  - center: sylable center position
  - right: sylable right position
  - x: sylable horizontal position by alignment
  - top: sylable top position
  - middle: sylable middle position
  - bottom: sylable bottom position
  - y: sylable vertical position by alignment
- words: raw text in word chunks with following fields:
  - i: word index
  - start_time: word start time in milliseconds
  - mid_time: word mid time in milliseconds
  - end_time: word end time in milliseconds
  - duration: word duration in milliseconds
  - text: word text
  - prespace: word spaces number in front
  - postspace: word spaces number behind
  - width: word width
  - height: word height
  - ascent: word font ascent
  - descent: word font descent
  - internal_leading: word font internal leading
  - external_leading: word font external leading
  - left: word left position
  - center: word center position
  - right: word right position
  - x: word horizontal position by alignment
  - top: word top position
  - middle: word middle position
  - bottom: word bottom position
  - y: word vertical position by alignment
- chars: raw text in character chunks with followings fields:
  - i: character index
  - start_time: character start time in milliseconds
  - mid_time: character mid time in milliseconds
  - end_time: character end time in milliseconds
  - duration: character duration in milliseconds
  - text: character text
  - syl_i: index of sylable which contains the character
  - word_i: index of word which contains the character
  - width: character width
  - height: character height
  - ascent: character font ascent
  - descent: character font descent
  - internal_leading: character font internal leading
  - external_leading: character font external leading
  - left: character left position
  - center: character center position
  - right: character right position
  - x: character horizontal position by alignment
  - top: character top position
  - middle: character middle position
  - bottom: character bottom position
  - y: character vertical position by alignment
- leadin: dialog pretime / duration from last dialog to this one (in case there's none, it's 1000.1)
- leadout: dialog posttime / duration from this dialog to next one (in case there's none, it's 1000.1)

After call this function, you can get extended dialogs by calling dialogs().  
If dialogs are already being extended, this function will do nothing.  
This function may **throw the following exceptions**:
- std::invalid_argument
- std::runtime_error

### dialogIsExtended

```c++
bool dialogIsExtended() const;
```
Returns true if dialogs are already being extended, else it will return false.

### isSylAvailable

```c++
bool isSylAvailable() const;
```
Indicate dialogs' syllable is available or not.

### isWordAvailable

```c++
bool isWordAvailable() const;
```
Indicate dialogs' word is available or not.

### isCharAvailable

```c++
bool isCharAvailable() const;
```
Indicate dialogs' character is available or not.