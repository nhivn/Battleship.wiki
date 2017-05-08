##  DeploymentController:
1.(Missing comment)

 	`Public Sub HandleDeploymentInput()
        If SwinGame.KeyTyped(KeyCode.VK_ESCAPE) Then
            AddNewState(GameState.ViewingGameMenu)
        End If

        If SwinGame.KeyTyped(KeyCode.VK_UP) Or SwinGame.KeyTyped(KeyCode.VK_DOWN) Then
            _currentDirection = Direction.UpDown
        End If
        If SwinGame.KeyTyped(KeyCode.VK_LEFT) Or SwinGame.KeyTyped(KeyCode.VK_RIGHT) Then
            _currentDirection = Direction.LeftRight
        End If

        If SwinGame.KeyTyped(KeyCode.VK_R) Then
            HumanPlayer.RandomizeDeployment()
        End If

        If SwinGame.MouseClicked(MouseButton.LeftButton) Then
            Dim selected As ShipName
            selected = GetShipMouseIsOver()
            If selected <> ShipName.None Then
                _selectedShip = selected
            Else
                DoDeployClick()
            End If

            If HumanPlayer.ReadyToDeploy And IsMouseInRectangle(PLAY_BUTTON_LEFT, TOP_BUTTONS_TOP, PLAY_BUTTON_WIDTH, TOP_BUTTONS_HEIGHT) Then
                EndDeployment()
            ElseIf IsMouseInRectangle(UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP, DIR_BUTTONS_WIDTH, TOP_BUTTONS_HEIGHT) Then
                _currentDirection = Direction.LeftRight
            ElseIf IsMouseInRectangle(LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP, DIR_BUTTONS_WIDTH, TOP_BUTTONS_HEIGHT) Then
                _currentDirection = Direction.LeftRight
            ElseIf IsMouseInRectangle(RANDOM_BUTTON_LEFT, TOP_BUTTONS_TOP, RANDOM_BUTTON_WIDTH, TOP_BUTTONS_HEIGHT) Then
                HumanPlayer.RandomizeDeployment()
            End If
        End If
    End Sub`

2. Some statements are hidden:

  `Public Sub DrawDeployment()
        DrawField(HumanPlayer.PlayerGrid, HumanPlayer, True)

        Draw the Left/Right and Up/Down buttons
        If _currentDirection = Direction.LeftRight Then
            SwinGame.DrawBitmap(GameImage("LeftRightButton"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)
            'SwinGame.DrawText("U/D", Color.Gray, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP)
            'SwinGame.DrawText("L/R", Color.White, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)
        Else
            SwinGame.DrawBitmap(GameImage("UpDownButton"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)
            'SwinGame.DrawText("U/D", Color.White, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP)
            'SwinGame.DrawText("L/R", Color.Gray, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)
        End If

        DrawShips
        For Each sn As ShipName In [Enum].GetValues(GetType(ShipName))
            Dim i As Integer
            i = Int(sn) - 1
            If i >= 0 Then
                If sn = _selectedShip Then
                    SwinGame.DrawBitmap(GameImage("SelectedShip"), SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT)
                    '    SwinGame.FillRectangle(Color.LightBlue, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)
                    'Else
                    '    SwinGame.FillRectangle(Color.Gray, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)
                End If

                'SwinGame.DrawRectangle(Color.Black, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)
                'SwinGame.DrawText(sn.ToString(), Color.Black, GameFont("Courier"), SHIPS_LEFT + TEXT_OFFSET, SHIPS_TOP + i * SHIPS_HEIGHT)

            End If
        Next

        If HumanPlayer.ReadyToDeploy Then
            SwinGame.DrawBitmap(GameImage("PlayButton"), PLAY_BUTTON_LEFT, TOP_BUTTONS_TOP)
            'SwinGame.FillRectangle(Color.LightBlue, PLAY_BUTTON_LEFT, PLAY_BUTTON_TOP, PLAY_BUTTON_WIDTH, PLAY_BUTTON_HEIGHT)
            'SwinGame.DrawText("PLAY", Color.Black, GameFont("Courier"), PLAY_BUTTON_LEFT + TEXT_OFFSET, PLAY_BUTTON_TOP)
        End If

        SwinGame.DrawBitmap(GameImage("RandomButton"), RANDOM_BUTTON_LEFT, TOP_BUTTONS_TOP)

        DrawMessage()
    End Sub`

##DiscoveryController

3. Missing comment:

	  `Public Sub DrawDiscovery()
        Const SCORES_LEFT As Integer = 172
        Const SHOTS_TOP As Integer = 157
        Const HITS_TOP As Integer = 206
        Const SPLASH_TOP As Integer = 256

        If (SwinGame.KeyDown(KeyCode.VK_LSHIFT) or SwinGame.KeyDown(KeyCode.VK_RSHIFT)) And SwinGame.KeyDown(KeyCode.VK_C) Then
            DrawField(HumanPlayer.EnemyGrid, ComputerPlayer, True)
        Else
            DrawField(HumanPlayer.EnemyGrid, ComputerPlayer, False)
        End If

        DrawSmallField(HumanPlayer.PlayerGrid, HumanPlayer)
        DrawMessage()

        SwinGame.DrawText(HumanPlayer.Shots.ToString(), Color.White, GameFont("Menu"), SCORES_LEFT, SHOTS_TOP)
        SwinGame.DrawText(HumanPlayer.Hits.ToString(), Color.White, GameFont("Menu"), SCORES_LEFT, HITS_TOP)
        SwinGame.DrawText(HumanPlayer.Missed.ToString(), Color.White, GameFont("Menu"), SCORES_LEFT, SPLASH_TOP)
    End Sub

End Module`

##EndingGameController

4. missing comment:

	  `Public Sub DrawEndOfGame()
        DrawField(ComputerPlayer.PlayerGrid, ComputerPlayer, True)
        DrawSmallField(HumanPlayer.PlayerGrid, HumanPlayer)

        If HumanPlayer.IsDestroyed Then
            SwinGame.DrawTextLines("YOU LOSE!", Color.White, Color.Transparent, GameFont("ArialLarge"), FontAlignment.AlignCenter, 0, 250, SwinGame.ScreenWidth(), SwinGame.ScreenHeight())
        Else
            SwinGame.DrawTextLines("-- WINNER --", Color.White, Color.Transparent, GameFont("ArialLarge"), FontAlignment.AlignCenter, 0, 250, SwinGame.ScreenWidth(), SwinGame.ScreenHeight())
        End If
    End Sub`

5. missing comment:  

	`Public Sub HandleEndOfGameInput()
        If SwinGame.MouseClicked(MouseButton.LeftButton) _
            OrElse SwinGame.KeyTyped(KeyCode.VK_RETURN) _
            OrElse SwinGame.KeyTyped(KeyCode.VK_ESCAPE) Then
            ReadHighScore(HumanPlayer.Score)
            EndCurrentState()
        End If
    End Sub`

##GameController:

6. missing comment:

	`Private Sub GridChanged(ByVal sender As Object, ByVal args As EventArgs)
        DrawScreen()
        SwinGame.RefreshScreen()
    End Sub

    Private Sub PlayHitSequence(ByVal row As Integer, ByVal column As Integer, ByVal showAnimation As Boolean)
        If showAnimation Then
            AddExplosion(row, column)
        End If

        Audio.PlaySoundEffect(GameSound("Hit"))

        DrawAnimationSequence()
    End Sub

    Private Sub PlayMissSequence(ByVal row As Integer, ByVal column As Integer, ByVal showAnimation As Boolean)
        If showAnimation Then
            AddSplash(row, column)
        End If

        Audio.PlaySoundEffect(GameSound("Miss"))

        DrawAnimationSequence()
    End Sub`

7.

	 `Private Sub AttackCompleted(ByVal sender As Object, ByVal result As AttackResult)
        Dim isHuman As Boolean
        isHuman = _theGame.Player Is HumanPlayer

        If isHuman Then
            Message = "You " & result.ToString()
        Else
            Message = "The AI " & result.ToString()
        End If

        Select Case result.Value
            Case ResultOfAttack.Destroyed
                PlayHitSequence(result.Row, result.Column, isHuman)
                Audio.PlaySoundEffect(GameSound("Sink"))

            Case ResultOfAttack.GameOver
                PlayHitSequence(result.Row, result.Column, isHuman)
                Audio.PlaySoundEffect(GameSound("Sink"))

                While Audio.SoundEffectPlaying(GameSound("Sink"))
                    SwinGame.Delay(10)
                    SwinGame.RefreshScreen()
                End While

                If HumanPlayer.IsDestroyed Then
                    Audio.PlaySoundEffect(GameSound("Lose"))
                Else
                    Audio.PlaySoundEffect(GameSound("Winner"))
                End If

            Case ResultOfAttack.Hit
                PlayHitSequence(result.Row, result.Column, isHuman)
            Case ResultOfAttack.Miss
                PlayMissSequence(result.Row, result.Column, isHuman)
            Case ResultOfAttack.ShotAlready
                Audio.PlaySoundEffect(GameSound("Error"))
        End Select
    End Sub`

##GameLogic

###GameResources

8. this file

##GameState

###HighScoreController

9.

	`Private Sub LoadScores()
        Dim filename As String
        filename = SwinGame.PathToResource("highscores.txt")

        Dim input As StreamReader
        input = New StreamReader(filename)

        'Read in the # of scores
        Dim numScores As Integer
        numScores = Convert.ToInt32(input.ReadLine())

        _Scores.Clear()

        Dim i as Integer

        For i = 1 To numScores
            Dim s As Score
            Dim line As String

            line = input.ReadLine()

            s.Name = line.Substring(0, NAME_WIDTH)
            s.Value = Convert.ToInt32(line.Substring(NAME_WIDTH))
            _Scores.Add(s)
        Next
        input.Close()
    End Sub`

10. 

	`Private Sub SaveScores()
        Dim filename As String
        filename = SwinGame.PathToResource("highscores.txt")

        Dim output As StreamWriter
        output = New StreamWriter(filename)

        output.WriteLine(_Scores.Count)

        For Each s As Score In _Scores
            output.WriteLine(s.Name & s.Value)
        Next

        output.Close()
    End Sub`

###MenuController

11. hidden:

	`Public Sub DrawMainMenu()
        'Clears the Screen to Black
        'SwinGame.DrawText("Main Menu", Color.White, GameFont("ArialLarge"), 50, 50)

        DrawButtons(MAIN_MENU)
    End Sub`

12. hidden:

	 `Public Sub DrawGameMenu()
        'Clears the Screen to Black
        'SwinGame.DrawText("Paused", Color.White, GameFont("ArialLarge"), 50, 50)

        DrawButtons(GAME_MENU)
    End Sub`

13. hidden:

	`Public Sub DrawSettings()
        'Clears the Screen to Black
        'SwinGame.DrawText("Settings", Color.White, GameFont("ArialLarge"), 50, 50)

        DrawButtons(MAIN_MENU)
        DrawButtons(SETUP_MENU, 1, 1)
    End Sub` 

14. hidden:

	`Private Sub DrawButtons(ByVal menu As Integer, ByVal level As Integer, ByVal xOffset As Integer)
        Dim btnTop As Integer

        btnTop = MENU_TOP - (MENU_GAP + BUTTON_HEIGHT) * level
        Dim i as Integer
For i  = 0 To _menuStructure(menu).Length - 1
            Dim btnLeft As Integer
            btnLeft = MENU_LEFT + BUTTON_SEP * (i + xOffset)
            'SwinGame.FillRectangle(Color.White, btnLeft, btnTop, BUTTON_WIDTH, BUTTON_HEIGHT)
            SwinGame.DrawTextLines(_menuStructure(menu)(i), MENU_COLOR, Color.Black, GameFont("Menu"), FontAlignment.AlignCenter, btnLeft + TEXT_OFFSET, btnTop + TEXT_OFFSET, BUTTON_WIDTH, BUTTON_HEIGHT)

            If SwinGame.MouseDown(MouseButton.LeftButton) And IsMouseOverMenu(i, level, xOffset) Then
                SwinGame.DrawRectangle(HIGHLIGHT_COLOR, btnLeft, btnTop, BUTTON_WIDTH, BUTTON_HEIGHT)
            End If
        Next
    End Sub`

##UtilityController:

15.
	   `Public Sub DrawBackground()

        Select Case CurrentState
            Case GameState.ViewingMainMenu, GameState.ViewingGameMenu, GameState.AlteringSettings, GameState.ViewingHighScores
                SwinGame.DrawBitmap(GameImage("Menu"), 0, 0)
            Case GameState.Discovering, GameState.EndingGame
                SwinGame.DrawBitmap(GameImage("Discovery"), 0, 0)
            Case GameState.Deploying
                SwinGame.DrawBitmap(GameImage("Deploy"), 0, 0)
            Case Else
                SwinGame.ClearScreen()
        End Select

        SwinGame.DrawFramerate(675, 585, GameFont("CourierSmall"))
    End Sub

    Public Sub AddExplosion(ByVal row As Integer, ByVal col As Integer)
        AddAnimation(row, col, "Splash")
    End Sub

    Public Sub AddSplash(ByVal row As Integer, ByVal col As Integer)
        AddAnimation(row, col, "Splash")
    End Sub

    Private _Animations As New List(Of Sprite)()

    Private Sub AddAnimation(ByVal row As Integer, ByVal col As Integer, ByVal image As String)
        Dim s As Sprite
        Dim imgObj as Bitmap

        imgObj = GameImage(image)
        imgObj.SetCellDetails(40, 40, 3, 3, 7)

        Dim animation as AnimationScript
        animation = SwinGame.LoadAnimationScript("splash.txt")

        s = SwinGame.CreateSprite(imgObj, animation)
        s.X = FIELD_LEFT + col * (CELL_WIDTH + CELL_GAP)
        s.Y = FIELD_TOP + row * (CELL_HEIGHT + CELL_GAP)

        s.StartAnimation("splash")
        _Animations.Add(s)
    End Sub

    Public Sub UpdateAnimations()
        Dim ended As New List(Of Sprite)()
        For Each s As Sprite In _Animations
            SwinGame.UpdateSprite(s)
            If s.animationHasEnded Then
                ended.Add(s)
            End If
        Next

        For Each s As Sprite In ended
            _Animations.Remove(s)
            SwinGame.FreeSprite(s)
        Next
    End Sub

    Public Sub DrawAnimations()
        For Each s As Sprite In _Animations
            SwinGame.DrawSprite(s)
        Next
    End Sub

    Public Sub DrawAnimationSequence()
        Dim i as Integer
For i  = 1 To ANIMATION_CELLS * FRAMES_PER_CELL
            UpdateAnimations()
            DrawScreen()
        Next
    End Sub
End Module`

##AIHardPlayer:

16.

	 `Private Sub MoveToTopOfStack(ByVal row As Integer, ByVal column As Integer)
        Dim _NoMatch As New Stack(Of Target)()
        Dim _Match As New Stack(Of Target)()

        Dim current As Target

        While _Targets.Count > 0
            current = _Targets.Pop()
            If current.ShotAt.Row = row OrElse current.ShotAt.Column = column Then
                _Match.Push(current)
            Else
                _NoMatch.Push(current)
            End If
        End While

        For Each t As Target In _NoMatch
            _Targets.Push(t)
        Next
        For Each t As Target In _Match
            _Targets.Push(t)
        Next
    End Sub`

17. 
	
	`Private Sub AddTarget(ByVal row As Integer, ByVal column As Integer)

        If (row >= 0 AndAlso column >= 0 _
            AndAlso row < EnemyGrid.Height _
            AndAlso column < EnemyGrid.Width _
            AndAlso EnemyGrid.Item(row, column) = TileView.Sea) Then

            _Targets.Push(New Target(New Location(row, column), _CurrentTarget.ShotAt))
        End If
    End Sub`

###AIMediumPlayer
###AIOption
###AIPlayer
###AttackResult
###BattleshipGame
###Direction
###ISeaGrid
###Player
###ResultofAttack
###SeaGrid
###SeaGridAdapter
###Ship
###ShipName

18. 

	`Public Enum ShipName
    None = 0
    Tug = 1
    Submarine = 2
    Destroyer = 3
    Battleship = 4
    AircraftCarrier = 5
End Enum`

##Tile

19.

	` Public Property Shot() As Boolean
        Get
            Return _Shot
        End Get
        Set(ByVal value As Boolean)
            _Shot = value
        End Set
    End Property`

20.

	 `Public Property Ship() As Ship
        Get
            Return _Ship
        End Get
        Set(ByVal value As Ship)
            If _Ship Is Nothing Then
                _Ship = value
                If value IsNot Nothing Then
                    _Ship.AddTile(Me)
                End If
            Else
                Throw New InvalidOperationException("There is already a ship at [" & Row & ", " & Column & "]")
            End If
        End Set
    End Property`

21. 

	`Friend Sub Shoot()
        If (False = Shot) Then
            Shot = True
            If _Ship IsNot Nothing Then
                _Ship.Hit()
            End If
        Else
            Throw New ApplicationException("You have already shot this square")
        End If
    End Sub`



	
	
	
	

