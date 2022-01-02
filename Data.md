## Datasets Chosen to indicate Environmental Variables:


**Grid Emissions Per Borough:** https://data.london.gov.uk/dataset/london-atmospheric-emissions-inventory--laei--2016 


This dataset presents the total gas emissions of NOx, PM10, PM2.5 and CO2 in tonnes per year, for London boroughs in the years 2010, 2013, and 2016 (London Datastore, a, 2021). This data was used to indicate air pollution per borough, informed by studies conducted by Jorgenson et al. (2021) and Afoakwah et al. (2020), as outlined in our literature review. We decided to use the 2016 values, as they were the most recent, and subsequently, the most representative of our contemporary context. 

The dataset is available as an Excel file (XLSX format), and is thereby machine-readable, although this requires a Microsoft licence - proprietary software. It may be converted to CSV, and consequently read by Python without the aid of other packages. The data is structured (with headings), and is linked to other datasets on the site for research, indicating that it is of high-quality. 

Furthermore, this data was collected by TFL Air Quality and the Greater London Authority, and was acquired by us from the London Datastore (a, 2021). It is thus open data - freely accessible for public (re-)use, and may be combined with other information, as we do in our research project, so long as its source is attributed. 


Contains public sector information licensed under the Open Government Licence v2.0.


**Land Area and Population Density of Each Borough:**
https://data.london.gov.uk/download/land-area-and-population-density-ward-and-borough/cc4e7e08-3071-488f-bdd9-a62cb1ed1c5c/land-area-population-density-london.xlsx


This dataset presents the total land area and population density of each London borough in square kilometres, as of 2018 (London Datastore, b, 2021). This dataset was used to scale the total gas emissions and noise pollution data, to take into consideration that the size of boroughs may affect their gas emissions and number of noise complaints.

The dataset is available as both CSV and Excel (XLSX format) files, and is thereby machine-readable. Furthermore, the data is comprehensive, structured and clean. This data was collected by the Greater London Authority, and was acquired by us from the London Datastore (b, 2021). It is under Crown Copyright (Open Government Licence), and thus open data - freely accessible for public (re-)use, and may be combined with other information, as we do in our research, so long as its source is attributed. 


Contains public sector information licensed under the Open Government Licence v2.0.



**Land Use of Each Borough:**
https://data.london.gov.uk/dataset/land-use-ward 


We have collected this dataset to derive the total proportion of land in a London borough that is green space - one of the variables chosen to represent environmental factors, informed by Salgado et al.'s (2020) research. 

The dataset is available as both CSV and Excel (XLSX format) files, and is subsequently machine-readable, indicating it is of good quality. Furthermore, the dataset is clearly structured, and comprehensive, with no gaps in data collected. One key limitation, however, is that this data is from 2005, and thus may not be an accurate representation of current land use and green space per London borough. Nonetheless, it is still the most recent dataset of its kind available, and was useful for our investigation. 

This data was collected by the Ministry of Housing, Communities and Local Government, and was acquired by us from the London Datastore (c, 2021). It is open data - freely accessible for public (re-)use, and may be combined with other information, so long as its source is attributed. 


Contains public sector information licensed under the Open Government Licence v2.0.



**Noise Pollution Each Borough:**
https://data.london.gov.uk/dataset/public-health-outcomes-framework-indicators 


This dataset presents the total number of noise complaints in a borough per 1,000 people (London Datastore, d, 2021). We used this data to indicate noise pollution - one of the variables chosen to represent environmental factors as a whole - informed by Murphy and King’s (2014) research.

The dataset is available as an Excel file (XLSX format), and is thereby machine-readable, although this requires proprietary software - Microsoft. The data may be converted to a CSV format, and thus read by Python without the aid of other packages. Furthermore, this dataset is clearly structured, and includes many different Public Health indicators linked together, besides noise complaints, indicating it is of good-quality. However, one significant limitation of this dataset is that the the values for the City of London and Hackney (for the noise complaints information) have been combined (London Datastore d, 2021). Consequently, as outlined in our methodology, we had to derive different data points for Hackney and the City of London individually, which may have introduced inaccuracies. Nevertheless, this dataset is the highest quality one of its kind available, and was useful for our investigation.

Comparatively, another dataset we considered for this variable was by Cirrus Research (2017). However, whilst this is more comprehensive and presents values for all 33 boroughs, the data was only available as an infographic - closed data. Moreover, whilst they acknowledge the data was gathered from government sites via Freedom of Information requests, the appropriate links and references are not given (Cirrus Research 2017). Hence, this dataset was discarded, in favour of the one we selected. 


Indeed, the dataset we selected was collected by Public Health England, and acquired by us from the London Datastore (d, 2021). It is open data - freely accessible for public (re-)use, and may be combined with other information, so long as its source is attributed. 


Contains public sector information licensed under the Open Government Licence v2.0.
