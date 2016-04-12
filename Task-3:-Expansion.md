აღწერეთ რა ცვლილებები შეიტანეთ თქვენთვის მონიჭებული Issue-ს განსახორციელებლად.

### #1. Advancing from level to level


### #2. Sinking wall


### #3. Dark room


### #4. Bomb-bricks
ამ ამოცანისთვის გამოვიყენე inheritance. BombBrick-ის ფუნქციონალის უმეტესი ნაწილი NormalBrick-ისას ემთხვევა, ამიტომ, განვავრცე NormalBrick და და მხოლოდ interact მეთოდში შევიტანე ცვლილება. ამოცანის შესასრულებლად BombBrick-ს მეზობელი აგურებისთვის უნდა შეეტყობინებინა აფეთქების შესახებ. თავდაპირველად, არ ჩავთვალე საჭიროდ, რომ ამ აგურს ლეველის სხვა ობიექტებზე ჰქონოდა წვდომა, ამიტომ, პირველი ვერსიით, აფეთქების დროს, interact მეთოდში BombBrick იძახებდა observer-ის, Room-ის მეთოდს, რომელშიც ხდებოდა სხვა ობიექტების ნოტიფიკაცია. ამ ვერსიაში პრობლემა ის იყო, რომ Room-ის ზოგადობა ირღვეოდა, მას უჩნდებოდა dependency კონკრეტული ტიპის Gobj-ზე (BombBrick-ზე), ამიტომ, საბოლოო ვერსიისთვის, გადავწყვიტეთ, BombBrick-ისთვის გადაგვეცა Room კონსტრუქტორში, და უკვე კლასის შიგნით გახდა შესაძლებელი მეზობელი აგურებისთვის აფეთქების შესახებ შეტყობინება.

### #5. Scrolling wall


### #6. Speed up
Ball კლასს დავუწერე შვილობილი კლასი SpeedingBall და გადავუტვირთე interact მეთოდი, რომელიც, გარდა სიჩქარის მიმართულების ცვლილებისა, ამოწმებს, მერამდენეჯერ დაეჯახა ბურთი აგურს და საჭიროების შემთხვევაში სიჩქარის ვექტორის სიგრძეს ცვლის. ამისათვის საჭირო იყო, რომ Speed კლასის მეთოდი SetLength ყოფილიყო public და ეს შევცვალე. იმისათვის, რომ ლეველს შეძლებოდა ბურთისათვის საწყისი სიჩქარის დაწესება, Room კლასს დავუმატე მეთოდი getBalls(). ლეველი სურვილისამებრ build-ში შექმნის საკუთარ ბურთს, დაუწესებს სიჩქარეს და ჩაამატებს Room-ში. ბოლოს, Game კლასის init მეთოდში მოწმდება არის თუ არა Room-ში ბურთი უკვე ჩამატებული, თუ არის, _ball-ს მიენიჭება ეს ბურთი, თუ არ არის, შეიქმენა ახალი SpeedingBall().
Edit: getBall() გადავიდა Game კლასში.

### #8. Game over
   პროექტს დაემატა ახალი კლასები:  GameOverView და GameOverPresenter. შესაბამისად ახალი ფუნქციონალი ჩაემატა ViewFactory-ში და TerminalViewFactory-ში. GameOverView პასუხისმგებელია ეკრანზე გამოიტანოს თამაშის დამთავრების ტექსტი და მომხმარებელს მისცეს საშუალება აირჩიოს უნდა თუ არა თამაშის თავიდან დაწყება. მომხმარებლის input-ი გადაეცემა GameOverPresenter-ს, რომლის საშუალებითაც ViewController-ი ან აგრძელებს თამაშს ან წყვეტს.

### #9. Pause - save - restore


### #10. Wormhole


### #11. Lost ball removes one life and restarts


### #12. Score Counting


### #13. Expands the padlle


### #14. Gives The Player an extra paddle `P`


### #15. Allows The Player To Break Into The Next Level `B`


### #16. Splits The Energy Ball Into Three `D`


### #17. Catches The Energy Ball `G`


### #18. Enables the paddleTo Fire Laser Beams `L`


### #19. Brick types with points


### #20. Slows Down The Energy Ball `S`
დამატებული კლასები: SlowBallCapsule.
SlowBallCapsule არის Capsule-ის შვილობილი კლასი, რომელიც ანახევრებს ბურთის(ების) სიჩქარეს. მიმდინარე ჩოგანს ანაცვლებს TimerPaddle-ით, რომელიც 5 წამის შემდეგ ჩოგანს აჯახებს ReturnCapsule-ს რომელიც ბურთს(ებს) აჩქარებს. 

### #21. Multiple hits to destroy _gray_ wall
დამატებული კლასები: MyBrick, GrayTestLevelBuilder. 
MyBrick არის Brick ობიექტის შვილობილი და გადატვირთული აქვს interact მეთოდი ისე, რომ სანამ ცვლადი n (default n = 2, აღწერილია MyBrick-ში) არ გახდება 0, მანამდე _isAlive არის true ანუ brick ცოცხალია და არ ქრება. გადატვირთული მაქვს ასევე isAlive() მეთოდი, ამის გარეშე გამოიძახებდა მშობელი კლასის (Brick)  isAlive() მეთოდს და პირველივე დარტყმისას გააქრობდა brick-ს. აქვს setN(int n) მეთოდი, რომ საჭირო ადგილებში სხვა კლასებიდან შეგვეძლოს n-ისთვის სასურველი მნიშვნელობის მინიჭება (მაგ. ტურების მიხედვით სხვადასხვა).
GrayTestLevelBuilder შევქმენი სატესტო ლეველი ჩემი ნაწილის დასატესტად, დავამატე LevelRegistry-შიც. BrickColor-ში დავამატე ‘gray’, CellContent-ში დავამატე ‘GrayBrick’ და BrickPresenter-ის color2content-ში ჩავამატე  GrayBrick-ის შემთხვევა, რომელიც აღწერილი მაქვს TerminalRoomView-ს updateCell მეთოდში (gray ფერი ვერ ვიპოვე და სხვა ფერები მივანიჭე); ბოლოს აღწერილი ნაბიჯები იმისთვის, რომ გამორჩეული იყოს მეტი სიცოცხლის მქონე აგური. 



### #22. Autopilot for 5sec
   **დამატებული კლასები:** TimerPaddle, AutopilotPaddle, AutipilotCapsule (A) და ReturnCapsule.  
TimerPaddle არის Paddle-ს შვილი, რომელსაც გადაეცემა გარკვეული დრო და კაფსულა, რომელსაც ამ დროის გასვლის შემდეგ ხელოვნურად დააჯახებს საკუთარ თავს. ამ კლასის ცაკლე გამოყოფა საშუალებას იძლევა ბევრი დროებითი ეფექტი დავამატოთ თამაშს.  
TimerPaddle-ის შვილია AutopilotPaddle და დამატებული აქვს ყოველ move()-ზე უახლოესი ბურთისკენ გადაადგილების ფუნქციონალი. შექმნისას მას გადაეცემა ReturnCapsule, რომელიც ჩოგანთან ინტერაქციისას ისევ ძველი ჩოგნით ჩანაცვლებას აკეთებს.  
   **ცვლილებები:** უახლოესი ბურთის მოსაძებნად მანძილის დათვლისას Point კლასის getDistance() გავხადე public. Paddle-ს დავუმატე setAlive მეთოდი 5 წამის შემდეგ ძველი ჩოგნის დასაბრუნებლად. ასევე, A-კაფსულის დაჯახების და მისი ეფექტის ვადის გასვლისას დავამატე ხმოვანი ეფექტები.

### #23. Boss fight


### #24. Kill capsule `K`


### #25. Swing implementation of level view


### #26. Swing implementation of room view


### #27. Paddle reflection angle depends on collision point
