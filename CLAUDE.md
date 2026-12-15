# CLAUDE.md

## What this is
RaPlace (Jang, Jung, Kim, IROS 2023): radar-only place recognition. Each Navtech scan is
turned into a Cartesian image, Radon-transformed into a sinogram, down-sampled, and |FFT|'d
along rho, which makes it translation-robust. Candidates are scored by circular
cross-correlation along theta in the frequency domain, so rotation does not matter. The
"mutable threshold" distance is (autocorrelation of the query - best cross-correlation)/1000.

## Layout
- `MATLAB/main.m`: evaluation loop that builds PR counters (based on Scan Context code).
  As released it does not run: `criteriaaa` and `revisitness` are undefined, and the paths
  are placeholders such as `/somewhere/...`.
- `MATLAB/pr_src/`: `generateRadon.m` (reads `<seq>/sensor_data/radar/backward_cart/*.png`
  and `<seq>/global_pose.csv`), `fast_dft.m`, `dist_btn_pose.m`, `loadData.m` (caches .mat
  files), `rowkey.m`, `osdir.m`. `sc_dist.m` and `linspecer.m` are unused.
- `PYTHON/RaPlace.py`: script port with hard-coded `D:/polar/...` paths that opens
  `plt.show()` windows. Its TN/FN split uses `real_dist` where it should use revisitness.
- `raplace_cpp/`: "RaPlace-Light" C++17/OpenCV library (`raplace.{hpp,cpp}`). It does
  polar->cart remap, Radon by rotate+column-sum, and an 18-column descriptor. `demo.cpp`
  prints timings only.
- `pr_results/`: the authors' PR counter .mat files and PDFs for MulRan and Oxford.

## Build / run (Docker, CPU only)
    docker build --progress=plain -t osrr/hyesu-jang__raplace:demo .
    docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void -v <data>:/data osrr/hyesu-jang__raplace:demo

`docker/run_demo.sh` does the following:
1. `fetch_parkinglot.sh` downloads the public MulRan ParkingLot sample: polar.zip and
   global_pose.csv, about 200 MB.
2. `polar_to_cart.py` backward-warps each scan into a 201x201 image at 1 m/px (CART_SIZE, CART_RES), written to `backward_cart/`.
3. `raplace_eval.m` runs in Octave with `pkg load image`. It calls the upstream
   `generateRadon`, `fast_dft` and `dist_btn_pose` inside a fixed copy of the main.m loop,
   then prints max F1 per revisit criterion.
4. `raplace_eval.cpp`, linked with `raplace_cpp/raplace.cpp`, writes per-query matches.
   `eval_cpp.py` scores them with the same protocol.
5. The demo prints `[demo] RESULT: PASS` if max F1 > 0.5 for both implementations at the
   largest criterion.

Env options: `REVISIT_CRITERIA`, `MAX_FRAMES`, `OUT_DIR`, `SEQ_DIR` (another MulRan-layout sequence).

## Notes
- No GPU is needed. MATLAB is not needed: Octave 6 + octave-image provide `radon` and `imresize`.
- Upstream CMake uses `-march=native`. The Dockerfile overrides it with `-O3` so the image is portable.
- Never edit the tracked upstream files. The fixes live in the `docker/` copies.
