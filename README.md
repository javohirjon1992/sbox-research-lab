# S-Box Research Lab

An offline Windows desktop research workbench for a deterministic finite-field 8 × 8 S-box.

Research author: **Javokhir Abdurazzokov**.

## Quick start

1. Open `SBoxLab.exe` on Windows 10/11, x64.
2. The application regenerates the 256-entry substitution and performs exact cryptographic analysis at startup.
3. Open **Matrices** to inspect the forward and inverse S-box, centered LAT, DDT, and 64 SAC probabilities. LAT/DDT navigation covers the entire 256 × 256 matrix.
4. Open **Comparison** to inspect the 22 rows under the original indices and four sensitivity scenarios.
5. Open **Image experiments**, choose a benchmark or a local image, and run the selected experiment. **Run all four** computes all 800 differential trials.
6. Open **Export results** and save the complete computed session.

The application uses the native Windows API and the Go standard library. No Python, GPU, web browser, installation wizard, or network connection is required. The release executable is not code-signed; a Windows reputation warning may appear. Verify the source and build locally if preferred.

## Verified results

| Criterion | Computed value |
|---|---:|
| Bijective | Yes |
| Minimum / maximum component NL | 108 / 116 |
| Eight coordinate Boolean functions | 116 each |
| Graph algebraic immunity | 3 |
| Algebraic degree | 7 |
| Differential uniformity | 6 |
| Linear approximation probability | 0.078125 |
| Fixed / opposite fixed points | 0 / 0 |
| SAC minimum / maximum / mean | 0.46875 / 0.53125 / 0.50000 |
| SAC RMS deviation | 0.016105881350069 |
| Normalized ψ / ϕ / θ | 0.9725 / 0.9686 / 0.9812 |

The graph evaluation ranks at degrees 0, 1, 2, and 3 are 1, 17, 137, and 256. The degree-at-most-three nullity is 441. The component NL distribution is 169 at 108, 56 at 110, and 30 at 116. The original score and three moderate sensitivity variants rank the proposed S-box first; the linear/differential-only variant ranks it jointly eighth. Literature comparator inputs are the reported values supplied with the research archive, not independently regenerated permutations.

## Design and reproducibility

- The algebraic generator evaluates the two-coordinate exponent mapping over GF(16) with modulus `Z^4 + Z^3 + 1` and explicit invertible linear/affine operations. The published LUT is strictly a validation oracle.
- Fast Walsh–Hadamard transforms compute all component spectra and the centered LAT. Every input difference and input value is used in the DDT. All 64 SAC entries use all 256 inputs. Binary Gaussian elimination operates on bit-packed square-free graph monomials.
- The image experiments implement the supplied public test vectors, SHAKE256 stream derivation, Fisher–Yates permutation, masking, substitution and forward XOR diffusion. Images are prepared at 256 × 256; 100 deterministic trials are executed per channel. The four original bundled TIFF files cover eight channels and 800 trials. An identity-substitution control uses identical streams.
- Grayscale and RGB channels are evaluated independently. Ciphertext arrays are compared with the reference arrays, and recovery is checked byte by byte.
- PNG and JPEG custom inputs are supported, as is the uncompressed, single-strip, eight-bit RGB/grayscale TIFF profile used by the benchmarks. JPEG is appropriate only as an input format; exported ciphertext is lossless PNG. Custom images are processed with a separate public demonstration nonce.

The proposed S-box properties are distinct from cipher security. Composite rankings are dependent on criterion weights. The experimental image structure has independent channels, forward-only diffusion, public test vectors and no authentication. **Do not use this research demonstration to protect confidential data.**

## Build from source

Requirements: Go 1.25.5 (or compatible Go 1.25+), Windows x64 for the desktop app. No external Go dependencies.

From PowerShell:

```powershell
go test -v ./...
.\build_windows.ps1
```

Or run `build_windows.bat`. Outputs appear in `dist/`: the standalone Windows GUI and a console executable.

On Linux/macOS, the computational CLI works natively:

```bash
go test -v ./...
go run ./cmd/sboxlab-cli --full --out results
```

Windows cross-build:

```bash
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -trimpath -ldflags="-s -w -H=windowsgui" -o SBoxLab.exe ./cmd/sboxlab
```

### Command-line interface

```powershell
.\dist\SBoxLabCLI.exe --full --out results
.\dist\SBoxLabCLI.exe --benchmark 1 --out peppers_results
.\dist\SBoxLabCLI.exe --image "C:\Pictures\sample.png" --out custom_results
```

Without image options, the CLI verifies and exports only S-box analysis and comparative indices. Without `--out`, results go into a uniquely timestamped directory under the user's Documents/SBoxLab Results.

### Repository structure

```text
cmd/sboxlab/          Native Windows GUI
cmd/sboxlab-cli/      Portable CLI
internal/lab/        Algebraic construction, verification, experiments and export
internal/lab/data/   Supplied reference inputs and numerical validation oracles
reference-python/    Original supplied reproducibility implementation
.github/workflows/   Windows build and test automation
build_windows.ps1    Windows build script
build_windows.bat    Double-clickable build wrapper
```

The supplied Python reference is preserved separately for independent cross-checks; it is not needed to run the Go application. See `reference-python/README.md`.

## Automated testing and deployment

`go test -v ./...` verifies the cryptographic results and the four image experiments, including all 800 trial records and channel statistics against the supplied archived data. The Windows GitHub Actions workflow runs the test suite, cross-checks the builds and uploads the executables as an artifact.

The delivery builds were cross-compiled in a Linux environment; the portable computation was executed and verified there. Interactive desktop execution on a physical Windows machine remains a deployment check. No hardware speed, area, latency, side-channel, or secure-cipher claim is made by this project.

## GitHub upload

Create a repository (private is appropriate until distribution rights are confirmed), extract the source archive, then run:

```bash
git init
git add .
git commit -m "Initial S-Box Research Lab release"
git branch -M main
git remote add origin https://github.com/javohirjon1992/sbox-research-lab.git
git push -u origin main
```

A GitHub Actions build starts when the files are pushed. For a public release, attach the Windows package to a GitHub Release after validating runtime behavior on Windows.

## Citation and data provenance

Use the included `CITATION.cff` for software attribution. The benchmark TIFFs and reference results originate from the user's supplied reproducibility archive. The benchmark identifiers are USC-SIPI 4.2.07, 4.2.06, boat.512 and 5.2.10. Prior to public redistribution, confirm the applicable image and source-code permissions and any applicable restrictions. No third-party data license or open-source license is asserted by this package.
