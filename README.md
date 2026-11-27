# SeaDataNet CDI data from Beacon: example notebook

This repository contains a Jupyter notebook that gets SeaDataNet CDI data from a Beacon node in the D4Science infrastructure.
The notebook is for users of the EOSC-Marine project.

The notebook does these steps:

1. Connects to the Beacon node with your D4Science token.
2. Shows the datasets and the columns.
3. Builds a JSON query for subsurface temperature in the North Atlantic Ocean (sea area SDN:C19::1) in 2010.
4. Shows the JSON query that the notebook sends to Beacon.
5. Plots the data on a map and against depth.
6. Saves the data to a Parquet file.

The Beacon node accepts JSON queries. It does not accept SQL.

## Requirements

- Python 3.10 or later.
- Jupyter (JupyterLab, Jupyter Notebook or VS Code with the Jupyter extension).
- An account on the D4Science EOSC-Marine project.

The notebook installs the necessary Python packages: `beacon_api`, `matplotlib` and `cartopy`.

## Get a token

1. Go to the EOSC-Marine project page: https://eosc-dto.d4science.org/group/eosc-marineproject
2. Log in. If you do not have an account, create one.
3. In the top menu, select **How-tos** > **Authorization**.
   The direct link is: https://eosc-dto.d4science.org/group/eosc-marineproject/authorization
4. Get the token and copy it.

The token expires after some hours.
If you get the error `401 Unauthorized`, get a new token.

Do not share your token. Do not save your token in the notebook or in this repository.

## Run the notebook

1. Install Jupyter, if you do not have it:

   ```sh
   pip install jupyterlab
   ```

2. Start Jupyter in the folder of this repository:

   ```sh
   jupyter lab
   ```

3. Open `beacon-cdi-d4science-example.ipynb`.
4. Run the cells in sequence.
5. When the notebook asks for the token, paste the token and push **Enter**.

You can also set the token in the environment variable `BEACON_TOKEN` before you start Jupyter.
Then the notebook does not ask for the token.

```sh
export BEACON_TOKEN="<your token>"
```

On Windows PowerShell:

```powershell
$env:BEACON_TOKEN = "<your token>"
```

## Duration

The example query reads all dataset files on the Beacon node.
It takes approximately 2 minutes.

## Change the query

Change these parameters in the parameter cell:

| Parameter | Description |
|---|---|
| `REGION_NAME` | Name of the area, for the plot titles and the file name |
| `REGION_WKT` | Area as a WKT polygon. The notebook uses only the outer ring. |
| `MIN_DATE`, `MAX_DATE` | Time range in ISO 8601 format |
| `ROW_LIMIT` | Maximum number of rows. `None` gives all rows. |

Each column in the query must exist in the datasets, or the query fails.
Step 4 of the notebook shows how to list the columns of a dataset.

The data has these essential variables:
`subsurface_temperature`, `sea_surface_salinity`, `oxygen`, `nutrients`, `ocean_colour` and `surface_wind_speed_and_direction`.

Each essential variable can come from different SeaDataNet P01 parameters with different units.
For example, `oxygen` has values in micromoles per kilogram, micromoles per litre, millilitres per litre and milligrams per litre.
Some source records also have an incorrect unit.
Always select the column `<variable>.units` and examine the units before you compare values.
## Links

| Item | Link |
|---|---|
| Beacon node (requires a token) | https://beacon-seadatanet.d4science.org/ |
| API overview (Swagger) | https://beacon-seadatanet.d4science.org/swagger/ |
| OpenAPI specification | https://beacon-seadatanet.d4science.org/openapi.json |
| `beacon_api` Python package | https://pypi.org/project/beacon-api/ |
| Beacon documentation | https://maris-development.github.io/beacon/ |
| Beacon source code and issues | https://github.com/maris-development/beacon |
| SeaDataNet P01 vocabulary | https://vocab.nerc.ac.uk/collection/P01/current/ |
| SeaDataNet L20 QC flags | https://vocab.nerc.ac.uk/collection/L20/current/ |
