This namespace is defined in shape.hpp.

## Functions

- [bounding](#bounding)
- [filter](#filter)
- [flatten](#flatten)
- [move](#move)
- [to_pixels](#to_pixels)

### bounding

```c++
std::tuple<double x0, double y0, double x1, double y1> bounding(std::string &shape);
```
Calculates the bounding box of shape shape.  
This function may **throw std::invalid_argument**.  
x0|y0 is the upper-left and x1|y1 the lower-right corner of the rectangle.

### filter

```c++
std::string
filter(std::string &shape,
       std::function<std::pair<double, double>(double x, double y, std::string &pointType)> &flt);
```
Filters points of shape shape by function flt and returns a new one.  
This function may **throw std::invalid_argument**.  
flt receives point coordinates x and y as well as the point type and have to return a pair contains 2 numbers, replacing x and y.

### flatten

```c++
std::string flatten(std::string &shape);
```
Converts all 3rd order bezier curves in shape shape to lines, creating a new shape.  
This function may **throw std::invalid_argument**.

### move

```c++
std::string move(std::string &shape, double x, double y);
```
Shifts points of shape shape horizontally by x and vertically by y, creating a new shape.  
This function may **throw std::invalid_argument**.

### to_pixels

```c++
std::vector<std::map<std::string, double>> to_pixels(std::string &);
```
Renders shape shape and returns pixels.  
This function may **throw std::invalid_argument**.  
The returned value is a vector of maps, each one with the following fields:
- x: horizontal position
- y: vertical position
- alpha: opacity