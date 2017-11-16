# RandomchaosMGBase.InputManagers.MouseStateManager
This class derives from GameComponent and manages all mouse input.

## Public Fields
### MouseState State
The MouseState this frame. Update in call to Update(GameTime gameTime)
### MouseState LastState
The MouseState last frame. Update in call to PreUpdate(GameTime gameTime)
### Point ScreenPoint
The integer based position of the mouse on the screen.
### Vector2 Position
The float based position of the mouse on the screen.
### Vector2 LastPosition
### Vector2 Direction
### Vector2 Velocity

## Public Properties
### Rectangle PositionRect
### bool LeftClicked
### bool RightClicked
### bool MiddleClicked
### bool XButton1Clicked
### bool XButton2Clicked
### bool InitialLeftButtonDown
### bool InitialRightButtonDown
### bool InitialMiddleButtonDown
### ButtonState LeftButtonState
### ButtonState RighttButtonState
### ButtonState MiddleButtonState
### bool LeftButtonDown
### bool RightButtonDown
### bool MiddleButtonDown
### bool XButton1ButtonDown
### bool XButton2ButtonDown
### int ScrollWheelValue
### int ScrollWheelDelta
### Vector2 PositionDelta

## Public Methods
### MouseStateManager(Game game)
### void Update(GameTime gameTime)
### PreUpdate(GameTime gameTime)