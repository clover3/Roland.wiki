grep --color=always -n -A 7 -B 7 '41)' result | less -R

-n : 라인표시 
-A : 검색결과 뒤에 7줄 표시
-B : 검색결과 앞에 7줄 표시

### hilight

make 결과를 표시하기

make 2>&1 | grep --color -iP "\^|warning:|error:|"

