# Data-sci-final
# Running these scripts in Visual Studio Code

## One-time setup
1. Install Python 3.10-3.12 (librosa/numba can fail on very new Python versions).
2. Install VS Code, then the extensions **Python** and **Jupyter** (both from Microsoft).
3. `File > Open Folder...` and open this `vscode` folder (important: scripts read/write relative paths).
4. Open the terminal (`Terminal > New Terminal`) and run:

   Windows:
       py -3.12 -m venv .venv
       .venv\Scripts\activate
   Mac/Linux:
       python3 -m venv .venv
       source .venv/bin/activate

   then:  pip install -r requirements.txt
5. `Ctrl/Cmd+Shift+P` > **Python: Select Interpreter** > choose the `.venv` one.

## Running
- Each file is split into `# %%` cells. Click **Run Cell** above a cell (or press Shift+Enter) to run it
  in the Interactive Window; plots appear inline.  **Run All** runs the whole file top to bottom.
- Or press the play button (top right) to run the whole file; plots open in pop-up windows.

## Order / what each file needs
| File | Needs |
|---|---|
| part1_1_mnist_mlp_replication.py | scikit-learn, matplotlib |
| part1_2_dimensionality_reduction.py | scikit-learn, matplotlib (t-SNE takes ~5-30 s) |
| part2_1_audio_gradient_boosting.py | librosa + `audio_data/barbie/*.wav`, `audio_data/puppy/*.wav` (edit `DATA_DIR` at top) |
| part2_2_audio_clustering.py | same data; keep it in the same folder as part2_1 (it imports it). Set `DEMO = True` to test without audio |
| part3_1_task1_mne_overview.py | mne; downloads ~1.5 GB "sample" data on first run |
| part3_1_task2_mne_strf.py | mne; downloads the small "mtrf" dataset on first run |

Plots that use `plt.savefig` also write PNGs into an `outputs/` folder next to the scripts.
