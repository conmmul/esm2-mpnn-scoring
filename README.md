I made this a while ago for the lab, but never uploaded to github.

It combines ESM-2 with ProteinMPNN to identify consensus substitutions. ESM-2 scores every single-residue substitution from the sequence alone. ProteinMPNN scores the same substitutions from the backbone structure alone. Because the two models see completely different inputs, a substitution that both like is a much stronger candidate than one that only one likes. Substitutions are ranked by the lower of the two percentiles, and each one is annotated with burial, interface contacts, disulfides and glycosylation sequons so risky ones can be flagged.

## Usage

Open [`esm2_mpnn_consensus.ipynb`](esm2_mpnn_consensus.ipynb) locally or in Colab ([open in Colab](https://colab.research.google.com/github/conmmul/esm2-mpnn-scoring/blob/main/esm2_mpnn_consensus.ipynb), with a GPU runtime), and run all cells.

Put your inputs in `data/` (git-ignored, so your sequence and structure never get committed), then edit the configuration cell (chains, residue offset, tags to ignore):

- `construct.fasta`: the expressed construct sequence
- `structure.pdb`: coordinates for the assembly
- `measurements.csv` (optional): columns `mutation,value`, only used to calibrate thresholds

Local install: `pip install -r requirements.txt`. ProteinMPNN is cloned automatically on first run.

## Output

Everything goes to `results/`. Start with `consensus_candidates.csv`. The other files include all scored substitutions, per-residue conservation, flagged and disagreeing substitutions, figures, and ChimeraX `.defattr` files for coloring the structure.
