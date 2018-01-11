# Swing

## Creating a window

In KtGUI, there are 2 ways to creating a window, you can make a class extend `KtSwingFrame` class, or you can invoke `frame` function.

### Extend KtSwingFrame

```kotlin
class Hello:KtSwingFrame(){
    init {
        exitOnClose // defaultCloseOperation = EXIT_ON_CLOSE
        
        label("hello,world") 
        
        pack()
        isVisible = true
    }
}
```

![hello,world](helloworld.png)

Becareful with `label("hello,world") `

### Invoke `frame` Function.

```kotlin
frame() {
    exitOnClose // defaultCloseOperation = EXIT_ON_CLOSE
    
    label("hello,world") 
            
    pack()
}
```

![hello,world](helloworld.png)

You don't need to set `isVisible` to `true` .