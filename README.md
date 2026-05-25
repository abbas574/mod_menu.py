# FNAF Ultimate OP Mod Menu

A lightweight Python-based modding tool for FNAF. This mod alters game variables in real-time to grant the player overpowered abilities, custom animatronic AI control, and instant win conditions.

## Features
- **God Mode / Infinite Power:** Never run out of electricity.
- **Insta-Win:** Instantly skip to 6 AM.
- **Freeze Animatronics:** Set all AI levels to 0 dynamically.
- **Chaos Mode:** Max out all AI levels instantly for a true challenge.
- import time
import os
import random

class FNAFOpMod:
    def __init__(self):
        # Default Game States
        self.current_hour = 12
        self.power_left = 100.0
        self.time_speed = 1.0  # Normal time progression
        
        # Animatronic AI Levels (0 = Disabled, 20 = Max/Aggressive)
        self.animatronics = {
            "Freddy": 1,
            "Bonnie": 3,
            "Chica": 1,
            "Foxy": 0
        }
        
        # Mod Toggles
        self.infinite_power = False
        self.frozen_ai = False

    def clear_screen(self):
        os.system('cls' if os.name == 'nt' else 'clear')

    def display_status(self):
        self.clear_screen()
        print("=========================================")
        print("      FNAF ULTIMATE OP MOD MENU          ")
        print("=========================================")
        print(f" Time: {self.current_hour} AM | Power: {self.power_left:.1f}%")
        print("-----------------------------------------")
        print(" [Active Mod Status]")
        print(f" Infinite Power: {'[ON]' if self.infinite_power else '[OFF]'}")
        print(f" Frozen AI:      {'[ON]' if self.frozen_ai else '[OFF]'}")
        print("-----------------------------------------")
        print(" [Current Animatronic AI Levels]")
        for name, lvl in self.animatronics.items():
            print(f" - {name}: Level {lvl}")
        print("=========================================")
        print(" [HOTKEYS] ")
        print(" 1: Toggle Infinite Power (OP)")
        print(" 2: Freeze All Animatronics (OP)")
        print(" 3: Max All AI Levels (Chaos Mode)")
        print(" 4: Instant Win (Skip to 6 AM)")
        print(" 5: Exit Mod Menu")
        print("=========================================")

    def run_mod_loop(self):
        while True:
            self.display_status()
            choice = input("Select an option to inject mod: ").strip()

            if choice == "1":
                self.infinite_power = not self.infinite_power
                if self.infinite_power:
                    self.power_left = float('inf') # Set power to infinity
                else:
                    self.power_left = 100.0

            elif choice == "2":
                self.frozen_ai = not self.frozen_ai
                if self.frozen_ai:
                    for name in self.animatronics:
                        self.animatronics[name] = 0
                else:
                    # Restore default starting AI
                    self.animatronics = {"Freddy": 1, "Bonnie": 3, "Chica": 1, "Foxy": 0}

            elif choice == "3":
                self.frozen_ai = False
                print("\n[!] Setting all animatronics to MAX aggressive level (20)...")
                for name in self.animatronics:
                    self.animatronics[name] = 20
                time.sleep(1)

            elif choice == "4":
                print("\n[+] Injecting Insta-Win code...")
                self.current_hour = 6
                self.display_status()
                print("\n🎉 CONGRATULATIONS! You survived until 6 AM! (OP Mod Win) 🎉")
                break

            elif choice == "5":
                print("\nExiting mod menu safely...")
                break
            else:
                print("\nInvalid selection. Try again.")
                time.sleep(0.5)

# Initialize and run the mod
if __name__ == "__main__":
    mod = FNAFOpMod()
    mod.run_mod_loop()
    git init
git add .
git commit -m "Initial commit of FNAF OP Mod Menu"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
