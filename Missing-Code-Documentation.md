## Code that does not have any comment documentation
       
## GameController.vb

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
        End Sub

## GameResources.vb

        Private Sub LoadFonts()
        NewFont("ArialLarge", "arial.ttf", 80)
        NewFont("Courier", "cour.ttf", 14)
        NewFont("CourierSmall", "cour.ttf", 8)
        NewFont("Menu", "ffaccess.ttf", 8)
        End Sub

        Private Sub LoadSounds()
        NewSound("Error", "error.wav")
        NewSound("Hit", "hit.wav")
        NewSound("Sink", "sink.wav")
        NewSound("Siren", "siren.wav")
        NewSound("Miss", "watershot.wav")
        NewSound("Winner", "winner.wav")
        NewSound("Lose", "lose.wav")
        End Sub
        
       ` private static void LoadMusic()`
	`{`
		`NewMusic("Background", "horrordrone.mp3");`
	`}`

`private static void ShowLoadingScreen()`
	`{`
		`_Background = SwinGame.LoadBitmap(SwinGame.PathToResource("SplashBack.png", ResourceKind.BitmapResource));`
		`SwinGame.DrawBitmap(_Background, 0, 0);`
		`SwinGame.RefreshScreen();`
		`SwinGame.ProcessEvents();`

		`_Animation = SwinGame.LoadBitmap(SwinGame.PathToResource("SwinGameAni.jpg", ResourceKind.BitmapResource));`
		`_LoadingFont = SwinGame.LoadFont(SwinGame.PathToResource("arial.ttf", ResourceKind.FontResource), 12);`
		`_StartSound = Audio.LoadSoundEffect(SwinGame.PathToResource("SwinGameStart.ogg", ResourceKind.SoundResource));`

		`_LoaderFull = SwinGame.LoadBitmap(SwinGame.PathToResource("loader_full.png", ResourceKind.BitmapResource));`
		`_LoaderEmpty = SwinGame.LoadBitmap(SwinGame.PathToResource("loader_empty.png", ResourceKind.BitmapResource));`

		`PlaySwinGameIntro();`
	`}`

	`private static void PlaySwinGameIntro()`
	`{`
		`const int ANI_X = 143;`
		`const int ANI_Y = 134;`
		`const int ANI_W = 546;`
		`const int ANI_H = 327;`
		`const int ANI_V_CELL_COUNT = 6;`
		`const int ANI_CELL_COUNT = 11;`

		`Audio.PlaySoundEffect(_StartSound);`
		`SwinGame.Delay(200);`

		`int i = 0;`
		`for (i = 0; i <= ANI_CELL_COUNT - 1; i++) {`
			`SwinGame.DrawBitmap(_Background, 0, 0);`
			`SwinGame.DrawBitmapPart(_Animation, (i / ANI_V_CELL_COUNT) * ANI_W, (i % ANI_V_CELL_COUNT) * ANI_H, ANI_W, ANI_H, ANI_X, ANI_Y);`
			`SwinGame.Delay(20);`
			`SwinGame.RefreshScreen();`
			`SwinGame.ProcessEvents();`
		`}`

		`SwinGame.Delay(1500);`

	`}`

	`private static void ShowMessage(string message, int number)`
	`{`
		`const int TX = 310;`
		`const int TY = 493;`
		`const int TW = 200;`
		`const int TH = 25;`
		`const int STEPS = 5;`
		`const int BG_X = 279;`
		`const int BG_Y = 453;`

		`int fullW = 0;`

		`fullW = 260 * number / STEPS;`
		`SwinGame.DrawBitmap(_LoaderEmpty, BG_X, BG_Y);`
		`SwinGame.DrawBitmapPart(_LoaderFull, 0, 0, fullW, 66, BG_X, BG_Y);`

		`SwinGame.DrawTextLines(message, Color.White, Color.Transparent, _LoadingFont, FontAlignment.AlignCenter, TX, TY, TW, TH);`

		`SwinGame.RefreshScreen();`
		`SwinGame.ProcessEvents();`
	`}`

	`private static void EndLoadingScreen(int width, int height)`
	`{`
		`SwinGame.ProcessEvents();`
		`SwinGame.Delay(500);`
		`SwinGame.ClearScreen();`
		`SwinGame.RefreshScreen();`
		`SwinGame.FreeFont(_LoadingFont);`
		`SwinGame.FreeBitmap(_Background);`
		`SwinGame.FreeBitmap(_Animation);`
		`SwinGame.FreeBitmap(_LoaderEmpty);`
		`SwinGame.FreeBitmap(_LoaderFull);`
		`Audio.FreeSoundEffect(_StartSound);`
		`SwinGame.ChangeScreenSize(width, height);`
	`}`


## GameController.cs

`private static void PlayHitSequence(int row, int column, bool showAnimation)`
	`{`
		`if (showAnimation) {`
			`UtilityFunctions.AddExplosion(row, column);`
		`}`
		`Audio.PlaySoundEffect(GameResources.GameSound("Hit"));`
		`UtilityFunctions.DrawAnimationSequence();`
	`}`

	`private static void PlayMissSequence(int row, int column, bool showAnimation)`
	`{`
		`if (showAnimation) {`
			`UtilityFunctions.AddSplash(row, column);`
		`}`
		`Audio.PlaySoundEffect(GameResources.GameSound("Miss"));`
		`UtilityFunctions.DrawAnimationSequence();`
	`}`


