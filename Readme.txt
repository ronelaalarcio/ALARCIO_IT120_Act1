git init
git add .
git commit -m "Initial commit with base files"
git checkout -b ALARCIO_B1
git add Profile.txt
git commit -m "Add birth place, religion, parents info to Profile.txt
git checkout master
git checkout -b ALARCIO_B2
git add Education.txt
git commit -m "Add college, program, year level to Education.txt"
git checkout master
git checkout -b ALARCIO_B3
git add Background.txt
git rm -f Test.py
git commit -m "Update Background.txt and remove Test.py"
git checkout master
git checkout ALARCIO_B4
git add Readme.txt
git rm -f Test.py
git commit -m "Add Readme commands and remove Test.py"
git add origin https://github.com/ronelaalarcio/ALARCIO_IT120_Act1.git
git push -u origin master 
git push origin ALARCIO_B1 ALARCIO_B2 ALARCIO_B3 ALARCIO_B4
