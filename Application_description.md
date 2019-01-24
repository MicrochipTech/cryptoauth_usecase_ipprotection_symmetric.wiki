The IP protection use case is done for the Tic-Tac-Toe application which is based on an ASF example project.

## Summary of Tic-Tac-Toe Application for SAM Xplained Pro with OLED1 Xplained Pro
The *Tic-Tac-Toe* user application is meant to demonstrate the basic usage of the Buttons and OLED on the OLED1-XPRO with the SAMD devices. Tic-tac-toe (also known as noughts and crosses or Xs and Os) is a game for two players, X and O, who take turns marking the spaces in a 3×3 grid. The player who succeeds in placing three of their marks in a horizontal, vertical, or diagonal row wins the game.

The application is designed to run on a SAMD21 Xplained Pro Evaluation Board, with an OLED1 Xplained Pro Wing Board connected to EXT3 port.

After start-up, the application displays left, ok and right on the OLED which corresponds to the Button1, Button2 and Button3 on the OLED1-XPRO board. Press the middle button the OLED1-XPRO to start the application:
 - Button1 — Move the cursor point left side to highlight the grid.
 - Button2 — Select the grid of your choice.
 - Button3 — Move the cursor point right side to highlight the grid.


## Note
    Make sure the Jumper on SAMD21 is connected between PA03 and EXT3 for proper operation.