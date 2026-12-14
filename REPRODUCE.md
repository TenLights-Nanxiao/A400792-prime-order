# Reproducing the A400792 preprint

The mathematical text, Lean development and numerical evidence can be checked separately. The archive contains the two PDFs, their sources in **article**, the 45 Lean modules and computational sources in **verification**, and selected output logs in **reports**. The single-file proof is at the top level. Work in a clean extraction of [A400792-research.zip](https://github.com/TenLights-Nanxiao/A400792-prime-order/raw/refs/heads/main/A400792-research.zip).

## 1. Check the finite theorems

Use [Lean 4.36.0](https://github.com/leanprover/lean4/releases/tag/v4.36.0) with the standard library. The recorded run used commit 611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9. Start at the archive root.

~~~sh
lean --version
lean A400792.lean
~~~

The last section of the file prints 39 named declarations and their axiom reports. Some modules also print their own reports. The single file is generated from the modular sources, preserving their order and closing the implicit end-of-file scopes. To check the modular version from scratch, use Python 3.10 or later.

~~~sh
cd verification
python check_paper.py
~~~

The script accepts a path to a specific Lean executable as its optional first argument. It builds each module in a temporary directory and rejects build errors, warnings, placeholders in the audited results and unexpected axioms. The resulting local log is called **paper-lean.log**. To rebuild the single-file edition, run **python combine_lean.py** in the same directory. The combined file is written one level up.

| Paper | Lean declaration in the PrimeQueue namespace | Scope |
| --- | --- | --- |
| Greedy rule | original_rule, sequence_greedy, permutation | The initial 1 is handled separately |
| §2 | Built.closed, prime_order, composite_waits | Prime replacement and precedence |
| Theorem 1 | Paper.position, Paper.prime_precedence, Paper.least_factor_precedence | One-based position and order |
| Theorem 2 | Paper.upper | Elementary bounds |
| Theorem 2, right column | Paper.upper_six | Takes Upper.Landau as input |
| §§4–5 | Upper.Lower.ceiling_q, Paper.prime_budget, Paper.prime_bounds | Finite lower estimates |
| §6 | Paper.reversal, record_iff, Upper.Events.cost_iff_reversal, Upper.Events.cost_le_pairs | Inversion and pairing criteria |
| §§7–8 | Upper.Batches.block, Upper.Batches.universal, peak_source, in_window | Block and candidate lemmas |
| §9 | Upper.Lower.million_example, Upper.Lower.million_with_count | The second uses an external count |

In the lower-level development **sequence 0** denotes the first term after 1. The wrapper in **Paper.lean** gives **Paper.term 1 = 1** and **Paper.pos x** for every positive integer. The audited results use only propext, Classical.choice and Quot.sound. The asymptotic deductions and quoted external results are given as ordinary mathematical arguments. The Lean check does not establish priority, correctness of bibliographic metadata, correctness of an executable or the output of the 25-million-term computation.

## 2. Recompute the short examples

From the **verification** directory, use Python 3.10 or later with the standard library.

~~~sh
python example.py
python verify_records.py
python verify_progress_data.py
python verify_orders.py
python verify_batches.py --find
~~~

* **example.py** derives the first 39 terms directly from the defining rule. It verifies the block and all the outsider inequalities needed for the example in §7.
* **verify_records.py** checks the greedy priority of all 51,416 supplied terms. **verify_progress_data.py** compares the computed data with hashes of the published sequence data, checks the numerical bounds and counts the primes up to 1,000,003 in two ways. The count is 78,499.
* **verify_orders.py** checks the six observed waiting intervals. **verify_batches.py** first reconstructs the sets using the initial scores. It checks conditions (2) and (3), performs a corruption test, and only then compares the result with the ordered observations.
* The small run reconstructs all four early candidate tables from the short prefix. For the two long cases it takes the candidate tables as inputs. Use the next section to reconstruct those as well.

## 3. Regenerate and check the long table

This step is optional. Use a 64-bit environment with sufficient memory and free disk space, GNU C++17 with PBDS and threading, and Python 3.10+. Use a new output stem. The generator writes the numerical table and an event file. The original full table is omitted from the archive. These commands start in **verification**.

~~~sh
g++ -O3 -std=c++17 -pthread fast.cpp -o fast
g++ -O3 -std=c++17 -pthread rescore.cpp -o rescore
g++ -O3 -std=c++17 -pthread priority.cpp -o priority
g++ -O3 -std=c++17 -pthread window_audit.cpp -o window_audit
./fast 25000000 regenerated
./rescore regenerated.txt 25000000
./priority regenerated.txt 25000000 5
./window_audit regenerated.txt 25000000 regenerated-window.csv
python verify_progress_data.py regenerated.txt
python verify_orders.py regenerated.txt
python verify_batches.py --find --full regenerated.txt
~~~

For a quick generator test use **./fast 51416 small** and **./priority small.txt 51416 2**. On Windows the executable names have the usual .exe suffix. The last argument of **priority** is the number of disjoint candidate schedules (one to six). All use the same history. The rescorer checks eligibility and uniqueness. The priority program separately checks the minimum-choice condition. Its recorded full run examined 836,181,281 additional candidates.

Rows of the long table are the decimal position, a single space, the decimal value and a newline. The SHA-256 digest after normalizing line endings to CRLF, including the final row terminator, is

~~~text
16d8cb66746463949053312adcd4a7206326c0e237ddb8a5eaca50db736abad0
~~~

The extractor in the full batch check is built from **extract_batches.cpp**. Its six inputs are physically cut off after 38, 102, 153, 1,596, 831,954 and 15,054,994 terms. It receives only those prefixes. It reconstructs the next prime and scores and checks the resulting tables against **order-candidates.csv**. The search in **find_batches.py** uses those scores alone.

The descending scan in §8 skips intervals by a finite test. Every candidate examined is at most a billion and has at most nine distinct prime factors. For a proposed omitted prime b, replacing the remaining factors by the first ten primes other than b bounds H from above. If the minimum L on the interval exceeds that bound by more than 50,000, any retained value there must contain b. The program checks at every step that at most 50,000 larger values have been retained and aborts if that cap is exceeded. These constants apply only to the six computations. They are not assumed in the theorems.

## 4. Typeset the article

From **article**, run Tectonic (tested with 0.17.0) or XeLaTeX with the TeX Gyre, Latin Modern and Fandol fonts and xeCJK available.

~~~sh
tectonic A400792-en.tex
tectonic A400792-zh.tex
~~~

The released PDFs have optional explicit Unicode tables for the Fandol fonts. With PyMuPDF installed, run **python add_unicode.py A400792-en.pdf searchable-en.pdf** and repeat for the Chinese file. The script compares rendered pages and extracted text before and after adding the maps. Byte-identical PDF output is not expected with different build dates.

## 中文复核提要

解压完整包后，在顶层用 Lean 4.36.0 执行 **lean A400792.lean**，无需 Mathlib 或原始长表。进入 **verification** 目录执行 **python check_paper.py**，可以从 45 个源文件重建并核查指定的 39 项结论。第 2 节的五条 Python 命令可以单独运行。前四个候选表能用短表重新算出，后两例要核查候选表的生成过程，需按第 3 节重建长表。英文稿采用 CC BY 4.0，此许可不自动扩展到程序或中文译稿。
