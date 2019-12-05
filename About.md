# About

The software is licensed under the terms
  of the GNU General Public License version 3 (GPL3) and is distributed
  in the hope that it will be useful, but WITHOUT ANY WARRANTY; without
  even the implied warranty of MERCHANTABILITY or FITNESS FOR A
  PARTICULAR PURPOSE. See the GNU General Public License for more
  details.

parKVFinder and PyMOL parKVFinder Tools was developed by:

- \<author 1\> (\<e-mail 1\>)

- \<author 2\> (\<e-mail 2\>)

- ...

- \<author N\> (\<e-mail N\>) 


\<Institution\> (\<website\>).

If you have any further questions, inquires or if you wish to contribute
to parKVFinder project, please contact us at \<e-mail\>.

---

<!--### upload_wiki_documentation.sh-->
<!--#!/bin/bash-->

<!--# Get working directory-->
<!--WD=`pwd`-->
<!--WD=${WD:: -5}-->

<!--# Send wiki to GitHub-->
<!--git add .-->
<!--git commit -m "Uploading wiki"-->
<!--git push-->

<!--# Create PDF-->
<!--for file in `ls`; do-->

<!--  if [[ ! $file =~ "Home.md" ]] && [[ ! $file =~ "upload_wiki_documentation.sh" ]] && [[ ! $file =~ "_Sidebar.md" ]] ; then \-->

<!--    printf "> Creating PDF for $file in ${WD}/docs\n"; \-->

<!--    # Remove file if it exists in docs folder-->
<!--    if [ -f "${WD}/docs/${file:: -3}.pdf" ]; then \-->
<!--      rm "${WD}/docs/${file:: -3}.pdf"; \-->
<!--    fi-->
<!--    # Create PDF in docs folder using pandoc-->
<!--    pandoc $file -o $WD/docs/${file:: -3}.pdf; \-->

<!--    printf "\n"; \-->

<!--  fi-->

<!--  if [[ $file =~ "Home.md" ]]; then \-->
<!--    printf "> Creating README.md from $file in ${WD}\n"; \-->
<!--    cp $file ${WD}/README.md; \-->
<!--    printf "\n"; \-->
<!--  fi-->

<!--done-->

<!--# Get date for commits-->
<!--DATE=`date '+%d-%b-%Y'`-->

<!--# Send docs folder to GitHub-->
<!--cd ${WD}/docs-->
<!--git add .-->
<!--git commit -m "Updating documentation in ${DATE}"-->
<!--git push-->
<!--cd ${WD}/wiki-->

<!--# Send README.md to GitHub-->
<!--cd ${WD}-->
<!--git add README.md-->
<!--git commit -m "Updating README.md in ${DATE}"-->
<!--git push-->
<!--cd ${WD}/wiki-->
