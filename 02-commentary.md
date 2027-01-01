# 1
Created a game loop which generates a window which can be closed when the quit cross is pressed.

Imported pygame and initialised it.
Created a screen.

`while run:`

The program runs through the loop again and again until the conditions are met for it to stop. This is done using the while loop: while `run` is `True` the loop will continue.

```py
 for event in pygame.event.get():
        if event.type == pygame.QUIT:
            run = False
```
When the quit button is pressed on the window, an event is generated which has a type of `pygame.QUIT`. If this happens, the variable `run` is changed to `False` and the while loop stops.

# 2
Added the background. 

Added the background image to the image folder.

Loaded the image into main.py:
`background = pygame.image.load('./images/background.png')`

Scaled the image to the right size:
`background_scaled = pygame.transform.scale(background, (SCREEN_WIDTH, SCREEN_HEIGHT))`

Image is blitted onto the screen:
`screen.blit(background_scaled,(0, 0))`