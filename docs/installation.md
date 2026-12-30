# Installation and runtime prerequisites

## Required system tools

The README requires GDAL 3.6+ command-line utilities and Bash for shell patterns. On Ubuntu:

```bash
sudo apt-get update
sudo apt-get install gdal-bin
gdalinfo --version
gdal_translate --version
gdal_create --help
```

For Windows/macOS, use the official [GDAL installation guidance](https://gdal.org/en/stable/download.html) and verify that the installed GDAL build includes the GeoTIFF/COG drivers required by the examples. Do not assume a package name or driver set is identical across operating systems.

## Optional Python/xarray environment

The xarray pattern (Example 04) requires Python 3.11+ with xarray and rioxarray. These direct dependencies are declared in `requirements-xarray.txt`; versions are intentionally unpinned pending a tested compatibility matrix. Resolve and lock a compatible set before treating the environment as reproducible:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements-xarray.txt
python -c "import xarray, rioxarray; print(xarray.__version__, rioxarray.__version__)"
```

Windows PowerShell:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements-xarray.txt
python -c "import xarray, rioxarray; print(xarray.__version__, rioxarray.__version__)"
```

## Synthetic COG workflow

Example 01 expects a local GeoTIFF. Create a synthetic input and run the example:

```bash
mkdir -p examples/01-cog-creation/data
gdal_create -outsize 512 512 -bands 1 -burn 7 -a_srs EPSG:4326 -a_ullr -80.94 29.04 -80.91 29.01 examples/01-cog-creation/data/input.tif
bash examples/01-cog-creation/run.sh
```

The serving pattern additionally requires a separately installed/configured TiTiler service. Keep output under the example's disposable `output/` directory.

**Status: GDAL system path and optional Python dependencies documented; xarray versions, cross-platform driver availability, and serving integration remain unverified.**
