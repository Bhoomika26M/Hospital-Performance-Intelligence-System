# CareLens: Hospital Operations & Patient Analytics

CareLens turns hospital admission records into four simple dashboards, so anyone can see how busy a hospital is and where it is running tight.

Built as part of the Infosys Springboard virtual internship.

![Overview dashboard](docs/screenshots/overview.png)

## Dashboards

| Dashboard | Question it answers |
|---|---|
| Overview | How busy are we, how full are the beds, how long do patients stay? |
| Patient Flow | Which days are busiest, when is the peak load, how long are stays? |
| Departments | Which department performs best? |
| Resource Utilization | Are beds, staff and equipment used well? |

<details>
<summary>More screenshots</summary>

![Patient Flow](docs/screenshots/patient-flow.png)
![Departments](docs/screenshots/departments.png)
![Resource Utilization](docs/screenshots/resources.png)

</details>

## How it works

```mermaid
flowchart LR
    A[Raw data] --> B[Clean] --> C[KPIs] --> D[Dashboards] --> E[Test]
```

## Try it

Download `dashboard/index.html` and open it in a browser. No installation is needed.

To rebuild everything from the raw data:

```bash
pip install -r requirements.txt
cd scripts
python run_all.py
```

## KPIs

| KPI | Meaning |
|---|---|
| Total Admissions | Number of admissions in the period |
| Occupancy Rate | Patient-days ÷ licensed bed-days |
| Bed Utilization | Patient-days ÷ staffed bed-days |
| Average Length of Stay | Average days from admission to discharge |
| Readmission Rate | Share of admissions within 30 days of an earlier discharge |
| Efficiency Score | 40% stay length, 30% bed use, 30% satisfaction |

Full formulas are in [KPI Documentation](docs/KPI_Documentation.md).

## Data

- **Admissions:** Kaggle *Healthcare Dataset* (55,500 rows, synthetic).
- **Beds, staff, equipment and feedback:** simulated with a fixed seed, so results can be reproduced.
- **Departments:** grouped from each patient's medical condition.

See [Dataset Sources](docs/Dataset_Sources.md).

## Testing

All 13 automated data and KPI checks passed. See the [Testing Report](docs/Dashboard_Testing_Report.md) and [QA Checklist](docs/QA_Checklist.md).

## Project structure

```
CareLens/
├── data/        raw files, cleaned files, final Excel dataset
├── scripts/     Python pipeline
├── notebooks/   cleaning step explained cell by cell
├── dashboard/   HTML dashboard and storyboard PDF
└── docs/        methodology, user guide, testing, screenshots
```

## Limitations

- The data is synthetic or simulated, so this is not real hospital performance.
- Departments look similar because the admissions data is very evenly spread.
- There is no patient ID, so the readmission rate is approximate.

## Tools

Python, pandas, NumPy, HTML and JavaScript.
