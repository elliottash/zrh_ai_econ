# Zurich Summer School in AI & Applied Economics

Public course website and student materials for the 2026 summer school at ETH Zurich.

- Website: <https://zrh-ai-econ.com>
- Course chat: <https://summer-chat.zrh-ai-econ.com> (also `/chat` on the course website)
- Lab website: <https://ai-econ-lab.org>, maintained in [elliottash/ai-econ-lab](https://github.com/elliottash/ai-econ-lab)

## Lectures

Recordings of the eight Week 1 online lectures (31 August to 3 September 2026), free to watch without signing in.

| # | Lecture | Instructor | Video | Slides |
|---|---|---|---|---|
| 01 | Course introduction | Elliott Ash | [Video](https://ethz.zoom.us/rec/share/jyXygWF_jAAbcJOyLzsIWqqOk9VRQa0IN50HAiPLmsgRs22b-cmyd1qSk2hcc_U.fivfN-kbBwtU9c5h?startTime=1788172982000) | [PDF](slides/01-course-introduction.pdf) |
| 02 | ML basics, embeddings, and clustering | Andrea Ciccarone | [Video](https://drive.google.com/file/d/10ruyWLTbUT4AUnbbXtfY6vGcbjqAqLVH/view) | [PDF](slides/02-machine-learning-basics.pdf) |
| 03 | Text and image data | Andrea Ciccarone | [Video](https://ethz.zoom.us/rec/share/6MklkFVtuMa0UFqBSfX1n4sWuzi2VVaWkZ6wIe3oXaulFdEPIHGXfTHF-LMp9Ew.7A1y_ssjd1_HhyVP?startTime=1788185034000) | [PDF](slides/03-text-and-image-data.pdf) |
| 04 | ML and econometrics | Germain Gauthier | [Video](https://ethz.zoom.us/rec/share/mmV6sl8GibOcPShKsV88V0IqahjmDVJ7iaqfbNCQAT5279CmhjEWY0g0PAH24QyS.NwfLbFUeHAcCyW06?startTime=1788263155000) | [PDF](slides/04-ml-and-econometrics.pdf) |
| 05 | LLMs and alignment | Elliott Ash | [Video](https://ethz.zoom.us/rec/share/lhvM17BA4CJ8XHA7nzN0L6KgwYoUrNf98SlDMMRBn3-v3Jp13S_mxK_T1Ffgu-JU.uP0IqPbEeSIoDcVh?startTime=1788273906000) | [PDF](slides/05-llms-and-alignment.pdf) |
| 06 | Working with AI agents | Fabian Roeben | [Video](https://ethz.zoom.us/rec/share/_383fyIFZbJEI6JGHV_gd2ip3q1_nOgV83Y2ogxPEd1zGSLsBzOC8OCAoNvdKF30.fdiaJgVRlABq6nFX?startTime=1788350216000) | [PDF](slides/06-working-with-ai-agents.pdf) |
| 07 | Software development with AI | Fabian Roeben | [Video](https://ethz.zoom.us/rec/share/a_kz3Ehmyt1qTDBWDcYSY0Hcul2YxZWE1CxScdfmeS10rD6f6kZr0fp0qHZHVT8T.ANEy5sZQgZ5zii_m?startTime=1788358389000) | [PDF](slides/07-building-research-software-with-ai.pdf) |
| 08 | Running LLMs for economic experiments | Felix Drinkall | [Video](https://ethz.zoom.us/rec/share/raia3Zj3NNP7BZVbZBX6i8yygsEuplGal_wwUfS3Q4kJbIEsiYAZRWIh1EXlH4Fx.RKBWlXKcNJJzgxQt?startTime=1788436520000) | [PDF](slides/08-training-llms.pdf) |

## Contents

- `index.html` and `assets/` — course homepage, schedule, and styling
- `slides/` — released lecture handouts and syllabus
- `notebooks/` — student notebooks
- `assignments/` — public problem set, dataset, and build script

Private instructor sources remain in the separate teaching repository.

## Build and deploy

Run `python3 scripts/build_site.py` to validate local links and stage the public site in `build/`.
Run `./deploy.sh` to build, dry-run the upload, deploy to
`deploy@138.201.189.28:/opt/zrh-ai-econ/site/`, and check production.
Only the explicit public files are uploaded. No Node.js build is needed.
Nginx routing is recorded in `ops/zrh-ai-econ.nginx.conf`.

The summer-school homepage was restored from commit `1649f8c` on 2026-09-22.
The subsequent uncommitted lab implementation was preserved and moved to its own repository.
Existing `/summer-school/2026/` links redirect to the course homepage, and former
lab routes (`/people/`, `/research/`, `/grants/`, `/kb/`) redirect to `ai-econ-lab.org`.
Existing chat hostnames remain available.
