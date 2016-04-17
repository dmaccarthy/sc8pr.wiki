Sample usage...


``````
from wigs.sketch import Sketch, Sprite

def setup(sk):
    sk.setBackground("bg.png")
    Sprite(sk, "costume.png", posn=sk.center, spin=1.5, velocity=(1.0,-1.0))

Sketch(setup).run()
``````