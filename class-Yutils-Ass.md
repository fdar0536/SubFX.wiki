This class is defined in ass.hpp.

## Public member functions

- [create](#create)
- [stringToMs](#stringToMs)
- [msToString](#msToString)
- [stringToColorAlpha](#stringToColorAlpha)
- [colorAlphaToString](#colorAlphaToString)

### create

```c++
static std::shared_ptr<Ass> create();
```
Create class Ass object. If failed, it will return nullptr.

### stringToMs

```c++
uint64_t stringToMs(std::string &ass_ms);
```
Converts time to numeric.  
This function may **throw std::invalid_argument**.  
ass_ms is a string in ASS format H:MM:SS.XX (H=Hours, M=Minutes, S=Seconds, X=Milliseconds*10).  
It returns time in milliseconds.

### msToString

```c++
std::string msToString(uint64_t ms_ass);
```
It's the reverse function of [stringToMs](#stringToMs).

### stringToColorAlpha

```c++
std::tuple<uint8_t, uint8_t, uint8_t, uint8_t>
stringToColorAlpha(std::string &input);
```
tuple(r, g, b, a) = stringToColorAlpha(input)  
Converts color, alpha or color+alpha to numeric.  
This function may **throw std::invalid_argument**.  
input is a string as ASS color (&HBBGGRR&), alpha (&HAA&) or both (&HAABBGGRR).

### colorAlphaToString

```c++
std::string colorAlphaToString(std::vector<uint8_t> &input);
```
input = \[a\] or \[r, g, b\] or \[r, g, b, a\]  
Converts color or alpha to ASS presentation.  
This function may **throw std::invalid_argument**.  
input **must contain 1, 3 or 4 elements**.  
If input has 1 element, output will be an ASS alpha presentation(&HAA&).  
If input has 3 elements, output will be an ASS color presentation(&HBBGGRR&).  
If input has 4 elements, output will be an ASS alpha and color presentation(&HAABBGGRR).  