# Module GG4257 (Creating Sustainable Cities with Spatial Data Science)- Independent Research Project

**Content:** This repo contains the Jupyter notebooks and relevant data for my Independent Research Project - A Spatial Investigation of Public Park Provision, Accessibility and Environmental Inequalities in Bristol,UK.

**Major note to marker:** I have included some additional analysis in this project as I would like to keep it on my GitHub repo and potentially use it in future interviews to demonstrate how I combine my Maths and Geography degrees through coding (which you talked about in class). I did something similar with my GG3209 project and it helped me get my summer work experience! Following the feedback I received for GG3209, I have tried to label the additional content in the notebook section headings. I appreciate that I have included quite a lot of code, so please feel free to treat the following sections as supplementary when marking:

- Notebook 1: Sections 1.3 and 1.5.
- Notebook 2: Section 2.5.
- Notebook 3: Sections 3.5, 3.6 and 3.8.
- Notebook 4: Sections 4.5–4.8.
- Notebook 5: Additional content notebook, extending and applying the taught methods.

These sections should still be executed if reproducing the full project.

- [Notebook 1 - Data Collection](Notebook_1_Data_Collection.ipynb) - Collecting and checking the original datasets and documenting the data sources
- [Notebook 2 - Spatial Processes](Notebook_2_Spatial_Processes.ipynb) - Preparing the geographical datasets and investigating conventional park provision
- [Notebook 3 - Park Accessibility](Notebook_3_Park_Accessibility.ipynb) - Network analysis, walking accessibility, cumulative opportunities, gravity and 2SFCA
- [Notebook 4 - Exploring Inequalities](Notebook_4_Exploring_Inequalities.ipynb) - Demographic and socioeconomic inequalities, geodemographic classification and additional Landsat environmental analysis
- [Notebook 5 - Park Characteristics and Resident Experience](Notebook_5_Park_Characteristics_Resident_Experience.ipynb) -> Additional analysis of park facilities, greenness, accessibility and resident survey results.

**Notes for reproducibility:**
1) GitHub -> Clone or download and extract the repository, then open a Conda terminal in the main project folder
2) Environment -> The notebooks were rerun using Python 3.10 in the Conda environment specified in [environment.yml](environment.yml). To create the environment and open JupyterLab please use:
conda env create -f environment.yml
conda activate gg4257-irp-clean
python -m ipykernel install --user --name gg4257-irp-clean --display-name "Python (gg4257-irp-clean)"
jupyter lab
3) Data -> The original datasets are included in [Data/raw](Data/raw/). Processed datasets are saved in [Data/processed](Data/processed/) and the figures referenced in the notebooks are included in [Data/Figures](Data/Figures/)
4) Execution -> Select the Python (gg4257-irp-clean) kernel and run Notebooks 1–5 in order, running all cells in each notebook before moving onto the next notebook. Keep the live API examples commented out to reproduce the results using the original data
5) Documentation -> Code comments and Markdown explanations describe the methods, results and limitations, with relevant references included within the notebooks

*Other additional notes:*
- The [sources.csv](Data/raw/sources.csv) file was created during the original data collection by recording the sources, queries, record counts and filenames in a pandas DataFrame and exporting it to a CSV. The dataset reference periods were added afterwards.
- [quality_of_life.csv](Data/raw/quality_of_life.csv) contains the selected ward-level park satisfaction and visitation indicators from Bristol's 2024/25 Quality of Life Survey.
- References: The main methods follow the GG4257 lab workbooks, with additional sources referenced within the individual notebooks. Data sources include Bristol City Council, ONS, [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) and USGS. The original providers' data licence and attribution conditions apply.

Coding sources:
The coding from this project combines my learnt coding from:
1) GG4257 Lab workbooks
2) Research done for Lab Assignments 1 & 2 for GG4257
3) W3Schools
Then since this is my finalproject and based more on individual coding choices and capabilities i have also incorporated code that i have learnt from:
4) The coding i have done throughout my Maths degree (BsC Geography and Maths)
5) The coding taught in GG3209 - prerequisite module
6) I then used my previous experience from my summer work experience at an engineering firm in asset management involved using Python, APIs and GIS to collect, process and visualise spatial datasets - hence this experience informed my approach to data collection, spatial processing and reproducibility within this project, which is why a lot of my coding entends a bt beyond the module taught code.