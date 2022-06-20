List of folders and their utility :

- `dags`
  - Contains all relevant code.
  - Airflow will scan this folder to find any declared DAGS to run.
  - This is structured based on business logic : Everything that is needed for one publisher is in a directory with its name.
  - Everything that is generic to multiple publishers is in the `common` folder.
