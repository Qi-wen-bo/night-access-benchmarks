# Night road access benchmarks

Replication material for *Night road access network design for two-echelon delivery under demand and drone availability uncertainty*.

[Download the benchmark archive](./night-access-benchmarks.zip) and extract it. The SHA-256 digest of the ZIP file is 18d3b4d35acea1d27f5ed4a185d12b2774f5fb28abed82baa41bfaa1c9d40e06. File-level checksums in MANIFEST.sha256 are relative to the extraction directory. Check them before running any scripts. Keep a clean copy because some scripts regenerate output files.

## Reproduce the checks

Use Python 3.9 in a fresh environment. From the extraction directory run

~~~sh
cd replication
python -m pip install -r requirements.txt
python verify_all.py
python tables11.py --check
~~~

The checks reprice stored solutions and validate design and bound calculations. They do not prove global optimality for every stored solution. See replication/README.md for the experiment sequence, seed conventions and instructions for rebuilding the tables and figures.

## File guide

- design9 and reports9 contain the common-access experiments and the corresponding summary records. Layouts 0 to 3 correspond to A to D.
- spatial contains the street-network experiments. The benchmark places orders and facilities on a road graph. Candidate permissions are experimental choices.
- data, results, extension, learning and validation contain the dispatch benchmarks, comparisons and independent checks.

Street map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The map does not establish actual access rights.
