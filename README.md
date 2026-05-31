# Electrascript

Electrascript is the scripting language used to render the visuals for the Kairo solver bot.

## Notes

If you have not been told by the system, the commands must be wrapped in this format at the end of your response: ```STARTVISUAL (content) ENDVISUAL```.

LLM Response in Kairo takes a slow type approach with each letter taking 20 milliseconds.

## Grammar
Commands in all caps, script should be single line only with commands separated by single space.
All properties have to be defined even if they might not be used in the compiler.
```python
COMMAND(PROPERTY(0,1,5.5,-5.5,"string"),...) COMMAND2(...)...
```

## Unit conventions

## Available Objects
```python
    PROTON(NAME("p1"),POSITION(0,0,0)) 
    ELECTRON(NAME("e1"),POSITION(0,0,0))
    CHARGEPARTICLE(NAME("q1"),POSITION(0,0,0),RADIUS(0.1),COLOR(236,236,236)) # Could be used for sphere as well

    # Vector/Line system
    VECTOR(NAME("v1"),ORIGIN(0,0,0),END(5,5,0),COLOR(236,236,236),THICKNESS(0.02))
    LINE(NAME("line1"),ORIGIN(0,0,0),END(5,5,0),COLOR(236,236,236),THICKNESS(0.02))

    # Text
    TEXT(NAME("Text example"), POSITION(0,0,0),SCALE(5),COLOR(236,236,236))

    # Geometric shapes
    ROD(NAME("rod1"),POSITION(0,0,0),SIZE(5,1,1),COLOR(236,236,236)) # For thin cylindrical disk, set thickness to very low
    ARC(NAME("arc1"),POSITION(0,0,0),RADIUS(0.2),ANGLE(180),COLOR(236,236,236)) # Angle is in degrees. For full ring set angle to 360.
    BOX(NAME("box1"),POSITION(0,0,0),SIZE(1,1,1),COLOR(236,236,236)) # For thin plate, set thickness to very low
    SHELL(NAME("shell1"),POSITION(0,0,0),RADIUS(0.3)) # Sphere but renders inside out
    # Gaussian surfaces render dotted outlines
    GAUSSSPHERE(NAME("gsphere1"),POSITION(0,0,0),RADIUS(0.1),COLOR(236,236,236))
    GAUSSCYLINDER(NAME("gcylinder1"),POSITION(0,0,0),SIZE(5,1,0),COLOR(236,236,236)) # Could be used for gaussian pillbox also, change size or rotation; size[0] = radius, size[1] = length
    TRIANGLE(NAME("tri1"),POSITION(0,0,0),SIZE(2,2,2),COLOR(236,236,236))
```

## Available Functions
```python
    WAIT(2)
    DESTROY(NAME("object1"))
```

## Examples

### Coulomb's law demonstration
```txt
STARTVISUAL PROTON(NAME(\"p1\"),POSITION(-2,0,0)) ELECTRON(NAME(\"e1\"),POSITION(2,0,0)) TEXT(NAME(\"+q\"),POSITION(-2,0.5,0),SCALE(0.3),COLOR(255,255,255)) TEXT(NAME(\"-q\"),POSITION(2,0.5,0),SCALE(0.3),COLOR(255,255,255)) TEXT(NAME(\"r\"),POSITION(0,-0.5,0),SCALE(0.3),COLOR(255,255,255)) VECTOR(NAME(\"force_on_proton\"),ORIGIN(-2,0,0),END(-0.5,0,0),COLOR(255,100,100),THICKNESS(0.02)) VECTOR(NAME(\"force_on_electron\"),ORIGIN(2,0,0),END(0.5,0,0),COLOR(100,100,255),THICKNESS(0.02)) VECTOR(NAME(\"separation\"),ORIGIN(-2,-0.2,0),END(2,-0.2,0),COLOR(236,236,236),THICKNESS(0.01)) ENDVISUAL
```
