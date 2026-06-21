# Ansh-Battleships
Batttleship game 
import tkinter as tk
import tkinter.messagebox as messagebox
import random

# --- CONFIGURATION ---
BOARD_SIZE = 10
SHIP_TYPES = [
    {"name": "Carrier", "length": 5},
    {"name": "Battleship", "length": 4},
    {"name": "Destroyer", "length": 3},
    {"name": "Submarine", "length": 3},
    {"name": "Patrol Boat", "length": 2}
]

class BattleshipCore:
    """Manages the backend coordinate logic for player and computer tracks."""
    def __init__(self):
        self.player_ships = {}  
        self.computer_ships = {}       
        self.player_occupied = set()   
        self.computer_occupied = set() 
        self.player_hits = set()
        self.player_misses = set()
        self.computer_hits = set()
        self.computer_misses = set()
        self.sunk_player_ships = set()
        self.sunk_computer_ships = set()
        self.generate_computer_fleet()

    def generate_computer_fleet(self):
        """Randomly maps out where the enemy fleet sits at the start."""
        for ship in SHIP_TYPES:
            placed = False
            while not placed:
                orientation = random.choice(["H", "V"])
                row = random.randint(0, BOARD_SIZE - 1)
                col = random.randint(0, BOARD_SIZE - 1)
                coords = []
                for i in range(ship["length"]):
                    r = row + (i if orientation == "V" else 0)
                    c = col + (i if orientation == "H" else 0)
                    coords.append((r, c))
                if all(0 <= r < BOARD_SIZE and 0 <= c < BOARD_SIZE for r, c in coords):
                    if not any((r, c) in self.computer_occupied for r, c in coords):
                        self.computer_ships[ship["name"]] = coords
                        for r, c in coords:
                            self.computer_occupied.add((r, c))
                        placed = True

    def check_newly_sunk(self, fleet_dict, hit_set, announced_set):
        """Checks if a whole ship was cleared out by a fresh hit."""
        for ship_name, coords in fleet_dict.items():
            if ship_name not in announced_set:
                if all(c in hit_set for c in coords):
                    announced_set.add(ship_name)
                    return ship_name
        return None

    def check_win_condition(self, fleet_dict, hit_set):
        """Returns true if all grid keys inside a fleet dictionary have been tagged."""
        all_coords = []
        for coords in fleet_dict.values():
            all_coords.extend(coords)
        return all(c in hit_set for c in all_coords)
class BattleshipGUI:
    """Draws the visual pop-up grid application frame window."""
    def __init__(self, root):
        self.root = root
        self.root.title("Python Battleship")
        self.root.resizable(False, False)
        
        self.core = BattleshipCore()
        self.current_ship_index = 0
        self.placement_orientation = "H" 
        self.player_buttons = {}
        self.computer_buttons = {}
        
        self.create_widgets()
        self.start_placement_phase()

    def create_widgets(self):
        """Generates labels, frame layers, buttons, and coordinates tracking boards."""
        self.status_label = tk.Label(self.root, text="", font=("Arial", 12, "bold"), pady=10)
        self.status_label.pack(side=tk.TOP, fill=tk.X)
        
        self.boards_frame = tk.Frame(self.root, padx=10, pady=10)
        self.boards_frame.pack()
        
        # --- PLAYER BOARD ---
        self.player_frame = tk.Frame(self.boards_frame)
        self.player_frame.pack(side=tk.LEFT, padx=15)
        tk.Label(self.player_frame, text="YOUR SHIPS", font=("Arial", 10, "bold")).grid(row=0, column=0, columnspan=BOARD_SIZE+1)
        
        # --- COMPUTER RADAR ---
        self.computer_frame = tk.Frame(self.boards_frame)
        self.computer_frame.pack(side=tk.LEFT, padx=15)
        self.computer_title = tk.Label(self.computer_frame, text="ENEMY RADAR (Locked)", font=("Arial", 10, "bold"), fg="gray")
        self.computer_title.grid(row=0, column=0, columnspan=BOARD_SIZE+1)
        
        headers = [chr(c) for c in range(ord('A'), ord('A') + BOARD_SIZE)]
        for col_idx, text in enumerate(headers):
            tk.Label(self.player_frame, text=text, width=3, fg="gray").grid(row=1, column=col_idx+1)
            tk.Label(self.computer_frame, text=text, width=3, fg="gray").grid(row=1, column=col_idx+1)
            
        for row_idx in range(BOARD_SIZE):
            tk.Label(self.player_frame, text=str(row_idx+1), width=3, fg="gray").grid(row=row_idx+2, column=0)
            tk.Label(self.computer_frame, text=str(row_idx+1), width=3, fg="gray").grid(row=row_idx+2, column=0)
            
            for col_idx in range(BOARD_SIZE):
                p_btn = tk.Button(self.player_frame, width=3, height=1, bg="#cce6ff", relief="groove")
                p_btn.config(command=lambda r=row_idx, c=col_idx: self.handle_player_grid_click(r, c))
                p_btn.grid(row=row_idx+2, column=col_idx+1)
                self.player_buttons[(row_idx, col_idx)] = p_btn
                
                c_btn = tk.Button(self.computer_frame, width=3, height=1, bg="#e0e0e0", relief="groove", state=tk.DISABLED)
                c_btn.config(command=lambda r=row_idx, c=col_idx: self.handle_computer_grid_click(r, c))
                c_btn.grid(row=row_idx+2, column=col_idx+1)
                self.computer_buttons[(row_idx, col_idx)] = c_btn

        self.control_frame = tk.Frame(self.root, pady=10)
        self.control_frame.pack(side=tk.BOTTOM, fill=tk.X)
        self.rotate_btn = tk.Button(self.control_frame, text="Orientation: Horizontal (Click to Change)", font=("Arial", 10), command=self.toggle_orientation)
        self.rotate_btn.pack()

    def start_placement_phase(self):
        """Walks you step-by-step through deploying your standard ships."""
        if self.current_ship_index < len(SHIP_TYPES):
            ship = SHIP_TYPES[self.current_ship_index]
            self.status_label.config(text=f"Deploy fleet! Click your board to place: {ship['name']} (Size: {ship['length']})", fg="blue")
        else:
            self.rotate_btn.pack_forget()
            self.start_battle_phase()

    def toggle_orientation(self):
        """Flips ship direction between horizontal and vertical alignment lines."""
        if self.placement_orientation == "H":
            self.placement_orientation = "V"
            self.rotate_btn.config(text="Orientation: Vertical (Click to Change)")
        else:
            self.placement_orientation = "H"
            self.rotate_btn.config(text="Orientation: Horizontal (Click to Change)")

    def handle_player_grid_click(self, row, col):
        """Verifies clear paths and updates board graphics when placing a ship."""
        if self.current_ship_index >= len(SHIP_TYPES):
            return 
        ship = SHIP_TYPES[self.current_ship_index]
        coords = []
        for i in range(ship["length"]):
            r = row + (i if self.placement_orientation == "V" else 0)
            c = col + (i if self.placement_orientation == "H" else 0)
            coords.append((r, c))
            
        for r, c in coords:
            if r >= BOARD_SIZE or c >= BOARD_SIZE:
                messagebox.showwarning("Out of Bounds", "Ship falls off the edge! Try again.")
                return
            if (r, c) in self.core.player_occupied:
                messagebox.showwarning("Collision", "Ships cannot overlap! Try again.")
                return
                
        self.core.player_ships[ship["name"]] = coords
        for r, c in coords:
            self.core.player_occupied.add((r, c))
            self.player_buttons[(r, c)].config(bg="#4d4d4d") 
            
        self.current_ship_index += 1
        self.start_placement_phase()

    def start_battle_phase(self):
        """Locks deployment configurations down and opens combat lines across enemy arrays."""
        self.status_label.config(text="Battle Commenced! Click Enemy Radar to fire.", fg="red")
        self.computer_title.config(text="ENEMY RADAR (Active)", fg="red")
        for btn in self.player_buttons.values():
            btn.config(state=tk.DISABLED)
        for btn in self.computer_buttons.values():
            btn.config(state=tk.NORMAL, bg="#cce6ff")

    def handle_computer_grid_click(self, row, col):
        """Triggers targeted projectile coordinates and handles visual results updates."""
        if (row, col) in self.core.player_hits or (row, col) in self.core.player_misses:
            return 
        if (row, col) in self.core.computer_occupied:
            self.core.player_hits.add((row, col))
            self.computer_buttons[(row, col)].config(bg="#ff3333", text="X", fg="white", state=tk.DISABLED) 
            sunk = self.core.check_newly_sunk(self.core.computer_ships, self.core.player_hits, self.core.sunk_computer_ships)
            self.status_label.config(text=f"💥 Sunk their {sunk}!" if sunk else "💥 Direct Hit!", fg="green")
        else:
            self.core.player_misses.add((row, col))
            self.computer_buttons[(row, col)].config(bg="#666666", text="O", fg="white", state=tk.DISABLED) 
            self.status_label.config(text="💦 Splash! Missed.", fg="blue")
            
        if self.core.check_win_condition(self.core.computer_ships, self.core.player_hits):
            self.end_game(True)
            return
        self.root.after(500, self.execute_computer_turn)

    def execute_computer_turn(self):
        """Fires a responsive automated defensive blast against your placement layout grid."""
        searching = True
        while searching:
            r = random.randint(0, BOARD_SIZE - 1)
            c = random.randint(0, BOARD_SIZE - 1)
            if (r, c) not in self.core.computer_hits and (r, c) not in self.core.computer_misses:
                searching = False
        if (r, c) in self.core.player_occupied:
            self.core.computer_hits.add((r, c))
            self.player_buttons[(r, c)].config(bg="#ff3333", text="X", fg="white") 
            sunk = self.core.check_newly_sunk(self.core.player_ships, self.core.computer_hits, self.core.sunk_player_ships)
            if sunk:
                messagebox.showwarning("Fleet Alert", f"⚠️ Enemy sank your {sunk}!")
        else:
            self.core.computer_misses.add((r, c))
            self.player_buttons[(r, c)].config(bg="#004d99", text="O", fg="white") 
        if self.core.check_win_condition(self.core.player_ships, self.core.computer_hits):
            self.end_game(False)

    def end_game(self, player_won):
        """Freezes layout functions completely to show the win status popup."""
        if player_won:
            messagebox.showinfo("VICTORY!", "🏆 Fleet destroyed! Victory is yours!")
        else:
            messagebox.showerror("DEFEAT", "💀 Your fleet was completely wiped out.")
        self.root.destroy()

if __name__ == "__main__":
    window = tk.Tk()
    game = BattleshipGUI(window)
    window.mainloop()

