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

## GameLogic.cs


        SwinGame.PlayMusic(GameMusic("Background"))

        SwinGame.StopMusic()

## HighScoreController.cs

    private const int NAME_WIDTH = 3;
    
    private const int SCORES_LEFT = 490;

...

private static void LoadScores() {
        string filename;
        filename = SwinGame.PathToResource("highscores.txt");
        StreamReader input;
        input = new StreamReader(filename);

..

        int i;
        for (i = 1; (i <= numScores); i++) {
            Score s;
            string line;
            line = input.ReadLine();
            s.Name = line.Substring(0, NAME_WIDTH);
            s.Value = Convert.ToInt32(line.Substring(NAME_WIDTH));
            _Scores.Add(s);
        }

... 

            s.Name = SwinGame.TextReadAsASCII();
            if ((s.Name.Length < 3)) {
                s.Name = (s.Name + new string(((char)(" ")), (3 - s.Name.Length)));
            }
            
            _Scores.RemoveAt((_Scores.Count - 1));
            _Scores.Add(s);
            _Scores.Sort();
            EndCurrentState();
        }

## UtilityFunction.cs

 public static void AddExplosion(int row, int col) {
        UtilityFunctions.AddAnimation(row, col, "Splash");
    }

public static void AddExplosion(int row, int col) {
        UtilityFunctions.AddAnimation(row, col, "Splash");
    }
    
    public static void AddSplash(int row, int col) {
        UtilityFunctions.AddAnimation(row, col, "Splash");
    }
    
    private List<Sprite> _Animations = new List<Sprite>();
    
    private static void AddAnimation(int row, int col, string image) {
        Sprite s;
        Bitmap imgObj;
        imgObj = GameImage(image);
        imgObj.SetCellDetails(40, 40, 3, 3, 7);
        AnimationScript animation;
        animation = SwinGame.LoadAnimationScript("splash.txt");
        s = SwinGame.CreateSprite(imgObj, animation);
        s.X = (FIELD_LEFT 
                    + (col 
                    * (CELL_WIDTH + CELL_GAP)));
        s.Y = (FIELD_TOP 
                    + (row 
                    * (CELL_HEIGHT + CELL_GAP)));
        s.StartAnimation("splash");
        _Animations.Add(s);
    }
    
    public static void UpdateAnimations() {
        List<Sprite> ended = new List<Sprite>();
        foreach (Sprite s in _Animations) {
            SwinGame.UpdateSprite(s);
            if (s.animationHasEnded) {
                ended.Add(s);
            }
            
        }
        
        foreach (Sprite s in ended) {
            _Animations.Remove(s);
            SwinGame.FreeSprite(s);
        }
        
    }
    
    public static void DrawAnimations() {
        foreach (Sprite s in _Animations) {
            SwinGame.DrawSprite(s);
        }
        
    }
    
    public static void DrawAnimationSequence() {
        int i;
        for (i = 1; (i 
                    <= (ANIMATION_CELLS * FRAMES_PER_CELL)); i++) {
            UtilityFunctions.UpdateAnimations();
            DrawScreen();
        }
        
    }

## AIHardPlayer.cs

    public Location Source {
            get {
                return _Source;
            }
        }
...

  internal Target(Location shootat, Location source) {
            _ShotAt = shootat;
            _Source = source;
        }
...

public bool SameColumn {
            get {
                return;
            }
        }

..

 private AIStates _CurrentState = AIStates.Searching;
    
    private Stack<Target> _Targets = new Stack<Target>();
    
    private List<Target> _LastHit = new List<Target>();
    
    private Target _CurrentTarget;
    
    public AIHardPlayer(BattleShipsGame game) : 
            base(game) {
    }

..

    public bool SameColumn {
            get {
                return;
            }
        }

    private AIStates _CurrentState = AIStates.Searching;
    
    private Stack<Target> _Targets = new Stack<Target>();
    
    private List<Target> _LastHit = new List<Target>();
    
    private Target _CurrentTarget;


    public AIHardPlayer(BattleShipsGame game) : 
            base(game) {
    }

## AIMediumPlayer

 public AIMediumPlayer(BattleShipsGame controller) : 
            base(controller) {
    }

## Player.cs

public Player(BattleShipsGame controller)
	{
		_game = controller;
		_playerGrid = new SeaGrid(_Ships);

		//for each ship add the ships name so the seagrid knows about them
		foreach (ShipName name in Enum.GetValues(typeof(ShipName))) {
			if (name != ShipName.None) {
				_Ships.Add(name, new Ship(name));
			}
		}

		RandomizeDeployment();
	}

..
public int Hits {
		get { return _hits; }
	}

...

public int Score {
		get {
			if (IsDestroyed) {
				return 0;
			} else {
				return (Hits * 12) - Shots - (PlayerGrid.ShipsKilled * 20);
			}
		}
	}

..

IEnumerator<Ship> IEnumerable<Ship>.GetEnumerator()
	{
		return GetShipEnumerator();
	}

..

public virtual void RandomizeDeployment()
	{
		bool placementSuccessful = false;
		Direction heading = default(Direction);

		//for each ship to deploy in shipist

		foreach (ShipName shipToPlace in Enum.GetValues(typeof(ShipName))) {
			if (shipToPlace == ShipName.None)
				continue;

			placementSuccessful = false;

			//generate random position until the ship can be placed
			do {
				int dir = _Random.Next(2);
				int x = _Random.Next(0, 11);
				int y = _Random.Next(0, 11);


				if (dir == 0) {
					heading = Direction.UpDown;
				} else {
					heading = Direction.LeftRight;
				}

				//try to place ship, if position unplaceable, generate new coordinates
				try {
					PlayerGrid.MoveShip(x, y, shipToPlace, heading);
					placementSuccessful = true;
				} catch {
					placementSuccessful = false;
				}
			} while (!placementSuccessful);
		}
	}

## Ship.cs

public int Column {
		get { return _col; }
	}

	public Direction Direction {
		get { return _direction; }
	}

	public Ship(ShipName ship)
	{
		_shipName = ship;
		_tiles = new List<Tile>();

		//gets the ship size from the enumarator
		_sizeOfShip = (int) _shipName;
	}

..

public void Hit()
	{
		_hitsTaken = _hitsTaken + 1;
	}

..

public bool IsDestroyed {
		get { return Hits == Size; }
	}

   