# About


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