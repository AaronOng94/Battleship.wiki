These are the codes that should have been documented:  
Player.vb
`<summary>
To assign the names to newly created ships.
</summary>
<value>The <c>_game = controller</c></value>
`
 Public Sub New(ByVal controller As BattleShipsGame)
        _game = controller

        'for each ship add the ships name so the seagrid knows about them
        For Each name As ShipName In [Enum].GetValues(GetType(ShipName))
            If name <> ShipName.None Then
                _Ships.Add(name, New Ship(name))
            End If
        Next

        RandomizeDeployment()
    End Sub

   2.
 ''' <summary>
''' Setting of ReadOnly Property that returns the length's value of a ship deducted 1
''' </summary>

 Public ReadOnly Property IsDestroyed() As Boolean
        Get
            'Check if all ships are destroyed... -1 for the none ship
            Return _playerGrid.ShipsKilled = [Enum].GetValues(GetType(ShipName)).Length - 1
        End Get
    End Property

3.
''' <summary>
''' Setting of ReadOnly Property that returns the number if hits.
''' </summary>

    Public ReadOnly Property Hits() As Integer
        Get
            Return _hits
        End Get
    End Property

4.
''' <summary>
'''  ReadOnly Property 
''' </summary>

    Public ReadOnly Property Score() As Integer
        Get
            If IsDestroyed Then
                Return 0
            Else
                Return (Hits * 12) - Shots - (PlayerGrid.ShipsKilled * 20)
            End If
        End Get
    End Property

5.
''' <summary>
''' Generate the random positions of the ships and checks whether the placement successful or not.
''' </summary>

    Public Overridable Sub RandomizeDeployment()
        Dim placementSuccessful As Boolean
        Dim heading As Direction

        'for each ship to deploy in shipist
        For Each shipToPlace As ShipName In [Enum].GetValues(GetType(ShipName))

            If shipToPlace = ShipName.None Then Continue For

            placementSuccessful = False

            'generate random position until the ship can be placed
            Do
                Dim dir As Integer = _Random.Next(2)
                Dim x As Integer = _Random.Next(0, 11)
                Dim y As Integer = _Random.Next(0, 11)


                If dir = 0 Then
                    heading = Direction.UpDown
                Else
                    heading = Direction.LeftRight
                End If

                'try to place ship, if position unplaceable, generate new coordinates
                Try
                    PlayerGrid.MoveShip(x, y, shipToPlace, heading)
                    placementSuccessful = True
                Catch
                    placementSuccessful = False
                End Try
            Loop While Not placementSuccessful
        Next
    End Sub

Ship.vb 
1.
''' <summary>
''' Property to return _col variable
''' </summary>
    Public ReadOnly Property Column() As Integer
        Get
            Return _col
        End Get
    End Property

2. 
''' <summary>
''' Property to return the _direction variable
''' </summary>
    
Public ReadOnly Property Direction() As Direction
        Get
            Return _direction
        End Get
    End Property

3. 
''' <summary>
''' The new method to access the new ship;s size in enumerator.
''' </summary>

    Public Sub New(ByVal ship As ShipName)
        _shipName = ship
        _tiles = New List(Of Tile)()

        'gets the ship size from the enumarator
        _sizeOfShip = _shipName
    End Sub

4.
''' <summary>
''' Increments the hits by 1
''' </summary>

    Public Sub Hit()
        _hitsTaken = _hitsTaken + 1
    End Sub

5.
''' <summary>
''' Property that returns the boolean value whether it is destroyed or not.
''' </summry>

    Public ReadOnly Property IsDestroyed() As Boolean
        Get
            Return Hits = Size
        End Get
    End Property