# API: fenstim

```nim
import fenstim
```

## **type** Fenster


```nim
Fenster = object
```

## **type** Draw


```nim
Draw = object
```

## **type** Point


```nim
Point = tuple[x, y: int]
```

## **proc** init


```nim
proc init(_: type Fenster; title: string; width: int; height: int; fps: int = 60): Fenster
```

## **proc** loop


```nim
proc loop(self: var Fenster): bool {forbids: [].}
```

## **proc** sleep


```nim
proc sleep(ms: int) {forbids: [].}
```

## **proc** time


```nim
proc time(): int64 {forbids: [].}
```

## **proc** `[]`


```nim
proc `[]`(self: Fenster; x, y: int): uint32 {forbids: [].}
```

## **proc** `[]=`


```nim
proc `[]=`(self: Fenster; x, y: int; color: SomeInteger)
```

## **proc** width


```nim
proc width(self: Fenster): int {forbids: [].}
```

## **proc** height


```nim
proc height(self: Fenster): int {forbids: [].}
```

## **proc** keys


```nim
proc keys(self: Fenster): array[256, cint] {forbids: [].}
```

## **proc** mouse


```nim
proc mouse(self: Fenster): tuple[x, y, click: int] {forbids: [].}
```

## **proc** modkey


```nim
proc modkey(self: Fenster): int {forbids: [].}
```

## **proc** targetFps


```nim
proc targetFps(self: Fenster): int {forbids: [].}
```

## **proc** targetFps=


```nim
proc targetFps=(self: var Fenster; fps: int) {forbids: [].}
```

## **proc** line


```nim
proc line(self: Draw; startPos, endPos: tuple[x, y: int]; color: SomeInteger;
 thickness: int = 1): seq[Point]
```

## **proc** paint


```nim
proc paint(self: Draw; points: seq[Point]; color: SomeInteger)
```

## **proc** draw


```nim
proc draw(self: var Fenster): Draw {forbids: [].}
```
