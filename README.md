Flappy Bird - Java Swing

Un clone al jocului Flappy Bird implementat în Java folosind Swing.

Descriere

Controlezi o pasăre care trebuie să treacă printre țevi fără să le atingă. La fiecare pereche de țevi trecută, primești un punct. Jocul se termină dacă pasărea lovește o țeavă sau cade jos.

Structura proiectului

FlappyBird/
├── src/
│   ├── App.java
│   ├── FlappyBird.java
│   ├── flappybirdbg.png      # imaginea de fundal
│   ├── flappybird.png        # sprite-ul păsării
│   ├── toppipe.png           # imaginea țevii de sus
│   └── bottompipe.png        # imaginea țevii de jos

Cum se joacă


SPACE — pasărea sare în sus
Evită țevile care vin din dreapta
Dacă mori, apasă SPACE din nou pentru a reîncepe


Funcționalități implementate


Randare grafică cu JPanel și paintComponent
Animație fluidă cu javax.swing.Timer la ~60 FPS
Generare aleatorie de țevi la fiecare 1.5 secunde
Detectare coliziuni între pasăre și țevi
Sistem de scor (0.5 puncte per țeavă trecută)
Ecran de Game Over cu scorul final
Restart la apăsarea SPACE după game over
Gravitație și viteză verticală pentru pasăre
