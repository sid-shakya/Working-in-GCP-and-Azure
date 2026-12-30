# Working in GCP and Azure

## Objective
This project compares how two major cloud platforms handle data and storage. In Google Cloud, I used BigQuery to write SQL queries against a public dataset of London bike rides. In Azure, I created a general-purpose storage account with geo-redundant replication and then deleted it. Together, the work shows how cloud data can be queried and how cloud resources can be created and removed, including why leftover resources can cost money.

## Skills Learned
- Finding and opening a public dataset in the BigQuery console
- Reading a table's schema and previewing its rows
- Writing SELECT, FROM, and WHERE queries in SQL
- Grouping and counting rows with GROUP BY and COUNT, and naming results with AS
- Sorting query results with ORDER BY, including ascending and descending order
- Creating an Azure storage account with redundancy settings, then deleting it safely

## Tools Used
- Google Cloud Console
- Google BigQuery (web console and query editor)
- Microsoft Azure portal
- Azure Storage account (general-purpose v2)

## Steps

### Task 1: Exploring the BigQuery Console
I opened the BigQuery console and starred the bigquery-public-data project so its datasets would show in my list. I then filtered the datasets for london and opened the london_bicycles dataset, which holds the cycle_hire and cycle_stations tables. In cycle_hire, the Schema tab listed each column, and I used the Preview tab to see sample rides and the total row count, about 83 million.

![Ref 1: BigQuery console after it opened, with the Welcome window and the free trial banner.](images/ref1.png)
*Ref 1: BigQuery console after it opened, with the Welcome window and a free trial banner showing $300 in credit.*

![Ref 2: Add data page with Star a project by name at the bottom of the left-hand list.](images/ref2.png)
*Ref 2: Add data page with Star a project by name at the bottom of the left-hand list.*

![Ref 3: Star a project box with bigquery-public-data typed in the Project name box.](images/ref3.png)
*Ref 3: Star a project box with bigquery-public-data typed in the Project name box.*

![Ref 4: Message confirming that bigquery-public-data was starred.](images/ref4.png)
*Ref 4: Message at the bottom of the screen confirming that bigquery-public-data was starred.*

![Ref 5: Datasets page filtered by london, showing the london_bicycles dataset.](images/ref5.png)
*Ref 5: Datasets page filtered by london, showing the london_bicycles dataset.*

![Ref 6: The london_bicycles dataset, which has two tables, cycle_hire and cycle_stations.](images/ref6.png)
*Ref 6: The london_bicycles dataset, which has two tables, cycle_hire and cycle_stations.*

![Ref 7: Schema tab of the cycle_hire table, with the list of columns.](images/ref7.png)
*Ref 7: Schema tab of the cycle_hire table, with the list of columns.*

![Ref 8: Preview tab of the cycle_hire table, showing the first rides and the total row count at the bottom.](images/ref8.png)
*Ref 8: Preview tab of the cycle_hire table, showing the first rides and the total row count at the bottom.*

![Ref 9: Preview tab scrolled to the end_station_name column, which shows station names such as Golden Square, Soho.](images/ref9.png)
*Ref 9: Preview tab scrolled to the end_station_name column, which shows station names such as Golden Square, Soho.*

### Task 1 (continued): Running SELECT, FROM, and WHERE
My first query selected end_station_name from the cycle_hire table. It returned 83,434,866 rows, and some rows were blank, which BigQuery shows as null. Then I added a WHERE rule to keep only rides with a duration of at least 1,200 seconds, which is 20 minutes. That query returned 26,441,016 rows. Dividing 26,441,016 by 83,434,866 gives about 32%, so roughly a third of London bike rides lasted 20 minutes or longer.

![Ref 10: Query editor with the SELECT end_station_name query. The bar at the bottom says the query will process 2.27 GB.](images/ref10.png)
*Ref 10: Query editor with the SELECT end_station_name query. The bar at the bottom says the query will process 2.27 GB.*

![Ref 11: Results of the first query, showing the end_station_name column and 83434866 total rows.](images/ref11.png)
*Ref 11: Results of the first query, showing the end_station_name column and 83434866 total rows.*

![Ref 12: Query editor with the SELECT * query using WHERE duration>=1200. The message says Query completed.](images/ref12.png)
*Ref 12: Query editor with the SELECT * query using WHERE duration>=1200. The message says Query completed.*

![Ref 13: Results of the WHERE query, showing ride durations such as 2460 and 3060 seconds, with 26441016 total rows.](images/ref13.png)
*Ref 13: Results of the WHERE query, showing ride durations such as 2460 and 3060 seconds, with 26441016 total rows.*

### Task 2: GROUP BY, COUNT, AS, and ORDER BY
GROUP BY combines rows that share a value. I grouped the rides by start_station_name, which returned 954 starting stations instead of 83 million rows. Adding COUNT(*) showed how many rides began at each station. I then used AS to name that count num_starts, which made the results easier to read. Last, I ran three ORDER BY queries. Sorting by station name put the list in alphabetical order. Sorting by the count from lowest to highest showed stations with a single ride. Adding DESC put Hyde Park Corner, Hyde Park first with 671,688 starts. That is about 0.8% of all rides, so even the busiest station accounts for less than 1% of the total.

![Ref 14: Query editor with the GROUP BY query. The results show 954 rows, so there are 954 starting stations.](images/ref14.png)
*Ref 14: Query editor with the GROUP BY query. The results show 954 rows, so there are 954 starting stations.*

![Ref 15: Results of the GROUP BY and COUNT query. The f0_ column shows the number of rides from each station.](images/ref15.png)
*Ref 15: Results of the GROUP BY and COUNT query. The f0_ column shows the number of rides from each station, such as 138784 rides from Waterloo Place, St. James's.*

![Ref 16: Query editor with COUNT(*) AS num_starts and the first results below it.](images/ref16.png)
*Ref 16: Query editor with COUNT(*) AS num_starts and the first results below it.*

![Ref 17: Results with the num_starts column, which shows the number of rides from each station.](images/ref17.png)
*Ref 17: Results with the num_starts column, which shows the number of rides from each station. For example, Whitehall Place, Strand has 258146 starts.*

![Ref 18: Query editor with ORDER BY start_station_name, which sorts the stations alphabetically.](images/ref18.png)
*Ref 18: Query editor with ORDER BY start_station_name, which sorts the stations alphabetically.*

![Ref 19: Alphabetical results, starting with Abbey Orchard Street, Abbotsbury Road, and Aberdeen Place.](images/ref19.png)
*Ref 19: Alphabetical results, starting with Abbey Orchard Street, Abbotsbury Road, and Aberdeen Place.*

![Ref 20: Query editor with ORDER BY num, which sorts from lowest to highest.](images/ref20.png)
*Ref 20: Query editor with ORDER BY num, which sorts from lowest to highest.*

![Ref 21: Lowest-to-highest results, starting with stations that had 1 ride.](images/ref21.png)
*Ref 21: Lowest-to-highest results, starting with stations that had 1 ride.*

![Ref 22: Query editor with ORDER BY num DESC, which sorts from highest to lowest.](images/ref22.png)
*Ref 22: Query editor with ORDER BY num DESC, which sorts from highest to lowest.*

![Ref 23: Highest-to-lowest results, with Hyde Park Corner, Hyde Park at the top.](images/ref23.png)
*Ref 23: Highest-to-lowest results, with Hyde Park Corner, Hyde Park at the top.*

### Azure Part 1: Create a General-Purpose v2 Storage Account
I signed in to the Azure portal and checked the subscription, Azure subscription 1. I searched for Storage accounts and opened the Storage center, which had no accounts. On the Basics tab, I selected the BonusLab2 resource group and named the account siddarthastorage2026, which uses only lowercase letters and numbers. I kept the region at East US, the Standard performance tier, and Geo-redundant storage. I also ticked the read-access option, which makes it read-access geo-redundant storage (RA-GRS). I left the other tabs at their defaults, checked the Review + create page, and created the account. The deployment succeeded, and the overview confirmed Standard performance, RA-GRS replication, and the StorageV2 account kind.

![Ref 24: Azure subscription overview for Azure subscription 1, with the account menu open at the top right.](images/ref24.png)
*Ref 24: Azure subscription overview for Azure subscription 1, with the account menu open at the top right.*

![Ref 25: Search bar showing Storage accounts in the results list.](images/ref25.png)
*Ref 25: Search bar showing Storage accounts in the results list.*

![Ref 26: Storage center page with no storage accounts and the Create button.](images/ref26.png)
*Ref 26: Storage center page with no storage accounts and the Create button.*

![Ref 27: Basics tab showing the subscription, Azure subscription 1, and the resource group, BonusLab2.](images/ref27.png)
*Ref 27: Basics tab showing the subscription, Azure subscription 1, and the resource group, BonusLab2.*

![Ref 28: Performance set to Standard and Redundancy set to Geo-redundant storage (GRS), with the read-access box ticked.](images/ref28.png)
*Ref 28: Performance set to Standard and Redundancy set to Geo-redundant storage (GRS), with the read-access box ticked.*

![Ref 29: Review + create page showing the Basics settings, including Read-access geo-redundant storage (RA-GRS).](images/ref29.png)
*Ref 29: Review + create page showing the Basics settings, including Read-access geo-redundant storage (RA-GRS) replication.*

![Ref 30: Review page showing the default Networking and Data protection settings, which I did not change.](images/ref30.png)
*Ref 30: Review page showing the default Networking and Data protection settings, which I did not change.*

![Ref 31: Review page showing more default settings for data protection and security.](images/ref31.png)
*Ref 31: Review page showing more default settings for data protection and security.*

![Ref 32: Deployment in progress for the resource group BonusLab2.](images/ref32.png)
*Ref 32: Deployment in progress for the resource group BonusLab2.*

![Ref 33: Deployment succeeded page, which says Your deployment is complete.](images/ref33.png)
*Ref 33: Deployment succeeded page, which says Your deployment is complete.*

![Ref 34: Overview of siddarthastorage2026 showing Standard performance, RA-GRS replication, and the StorageV2 account kind.](images/ref34.png)
*Ref 34: Overview of siddarthastorage2026 showing Performance Standard, Replication Read-access geo-redundant storage (RA-GRS), and Account kind StorageV2 (general purpose v2).*

![Ref 35: Overview page scrolled down, showing the blob, file, and security settings.](images/ref35.png)
*Ref 35: Overview page scrolled down, showing the blob, file, and security settings for my storage account.*

### Azure Part 2: Delete a Storage Account
I opened the Storage accounts list, which showed siddarthastorage2026 in the BonusLab2 resource group. I opened the account and clicked Delete. The panel listed the account and warned that its contents would be deleted too. Before the Delete button became active, I had to type the account name to confirm. After I confirmed the deletion, the portal reported that the account was deleted, and the Storage center showed no accounts. Deleting the account means it no longer incurs charges.

![Ref 36: Storage accounts list showing siddarthastorage2026 in the BonusLab2 resource group.](images/ref36.png)
*Ref 36: Storage accounts list showing siddarthastorage2026 in the BonusLab2 resource group.*

![Ref 37: Delete storage account panel, with the confirmation box still empty.](images/ref37.png)
*Ref 37: Delete storage account panel, with the confirmation box still empty.*

![Ref 38: Account name typed into the confirmation box, with the Delete button active.](images/ref38.png)
*Ref 38: Account name typed into the confirmation box, with the Delete button active.*

![Ref 39: Delete confirmation box asking if I am sure I want to delete the storage account and its contents.](images/ref39.png)
*Ref 39: Delete confirmation box asking if I am sure I want to delete the storage account and its contents.*

![Ref 40: Notice saying the storage account was successfully deleted.](images/ref40.png)
*Ref 40: Notice saying the storage account was successfully deleted.*

![Ref 41: Storage center page with no storage accounts, which confirms the account was deleted.](images/ref41.png)
*Ref 41: Storage center page with no storage accounts, which confirms the account was deleted.*

### Conclusion
In Google Cloud, I used BigQuery to query a public dataset of London bike rides with SELECT, WHERE, GROUP BY, COUNT, AS, and ORDER BY. The results showed that about 32% of rides lasted at least 20 minutes, and that Hyde Park Corner, Hyde Park was the busiest starting station with 671,688 starts. In Azure, I created a general-purpose v2 storage account with RA-GRS replication, then deleted it. The main lesson is that cloud resources cost money while they run, so I should check what I have created and remove anything I no longer need.
