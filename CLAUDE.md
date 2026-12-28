# CLAUDE.md

R-PCC (ICRA 2022, arXiv 2109.07717): lossy compression of single LiDAR scans through the range image.

## Pipeline
`tools/compress.py` / `decompress.py` (one file) and `compress_datalist.py` / `decompress_datalist.py` (lists) share the same steps:
1. `dataset/transformer.py` projects the cloud to a range image (`dataset/lidar_cfg/*.yaml`; 64 x 2000 for `Velodyne64E`; nearest return wins).
2. `utils/segment_utils.py`: ground plane by Open3D RANSAC, clusters by farthest point sampling (CUDA, `ops/fps`) or DBSCAN; each cluster is
   modelled by its mean depth (`point`) or a plane; residual = range - prediction.
3. `utils/compress_utils.py`: residual quantised with step `2 * accuracy` (uniform), or plus 0-0.06 by salience level (`--nonuniform`);
   contour map, index sequence, models and residuals are packed with bzip2, deflate or lz4 into the `.rpcc` file.
C++ helpers are one pybind11 source, `ops/cpp_modules/src/cpp_modules.cpp`, built five times under different names.

## Things to know
- The `.rpcc` file does not store its settings: pass the same flags (or yaml) to the decompressor.
- `--cpu` still calls the CUDA sampling operator, so a GPU is always needed.
- The decompressor assumes `cluster_num` clusters; DBSCAN files have another number.
- Output paths are built with `str.replace` on the extension: avoid `bin` or `rpcc` elsewhere in the paths.
- Needs PyTorch <= 1.10 (`THC/THC.h`), numpy < 1.24, scipy < 1.9, lz4 0.7.0, and the ChamferDistancePytorch submodule for `--eval`.

## Docker
`Dockerfile` (usage in its header) builds the CUDA and C++ extensions and Draco 1.4.1.
- `docker/evaluate.py`: default demo on the bundled scan; `--data <dir>` compares with Fig. 4, Fig. 5 and Table I on KITTI.
- `docker/fetch_data.py`: gets every 40th listed KITTI test frame from the public bucket by HTTP ranges.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/stevenwang30__r-pcc:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/stevenwang30__r-pcc:demo osrr/stevenwang30__r-pcc:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
