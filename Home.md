Welcome to the Raspberry_Pi wiki!

# Lessons Learned
It seems to be good practice to put `GPIO.cleanup()` in a `finally:` construct. Otherwise it might remain initialised when the code fails.
# Ressources
[Detailed interactive PIN Overview](https://pinout.xyz)
