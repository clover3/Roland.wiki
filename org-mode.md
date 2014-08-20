### 개요 ###
에버노트에 있는 여러 todo list를 걍 텍스트 파일로 관리하려고 하는데, emacs에
org-mode라는게 있다는걸 알게 됨.

Org is a mode for keeping notes, maintaining TODO lists, and doing project
planning with a fast and effective plain-text system. It is also an authorin
and publishing system.

대충 매뉴얼 보면서 해보고 있는데, 레알 ㄷㄷ함 ㄷㄷㄷㄷㄷ highlight를
이쁘게 잘 해줄 뿐만이 아니라, itemize / TODO item / checkbox / priority 지정
tagging / 심지어 table 등등까지 꽤나 잘 지원해주는 듯. emacs 역시 ㄷㄷ해...
이러니 내가 emacs를 안버릴 수가 없음.....

main todo list 관리는 아무래도 수첩에다가 손으로 하는게 좋을 것 같고,
손으로 쓰기엔 조금 양이 많으며 장기적인 기간을 가지는 todo list 관리는 plain
text file로 관리하면 좋을 것 같음. (org-mode를 사용해서.)

궁금한 사람은 http://orgmode.org/orgguide.pdf 에서 한 번 해보면 좋을 듯.
완전한 org manual은 280 페이지나 됨 ㄷㄷㄷㄷㄷㄷㄷ 엄청난 기능들이 다
들어있는듯. org-mode를 잘 쓰면 에버노트 저리가라 할 듯?

* written by pietype

###후기1###
오... 해볼수록 감탄이 절로 나옴..  footnote, hyperlink (web 뿐만아니라 local file간 링크 with line-number / target point도 됨) todo 관리도 생각보다 훨씬 체계적인듯 todo 관리만 본다면, 에버노트/구글캘린더 등등은 emacs에 비해서 쓰레기 수준인듯... 심지어 emacs는 lisp programming도 되서, 정말로 내가 원하는대로 todo 관리를 할 수가 있는듯.  agenda view라고 해서, 여러 개의 org 파일들을 remotely edit할 수도 있고, 퍼져있는 파일들에서 todo item들만 뽑아서 볼 수도 있음.  으아 지린다  내가 이걸 왜 인제서야 알았는지 매우 후회가 됨...  todo item에 priority를 줄 수 있으며, subtask로 나누면 done한 subtask의 비율을 알아서 계산해줌 todo item에 checkbox도 사용 가능함 으아  tagging도 할 수 있고, tag search도 가능함  캘린더랑도 연동이 됨  deadline 설정도 가능함  중요한건 이 모든 것들이 plain text에서 관리되고 있다는 점임!!! 자동적인건 다 emacs가 해줌!!!  bold, italic, underline, strike도 되고, 이 파일을 다른 형식으로 export도 된다고 함 ?  html, latex, pdf 등으로도 export 가능하다고 함 

###후기2###
어느 정도 써 본 결과, 정말 좋음!!! 문서(=파일)의 수가 어느정도 고정적인 경우이고 복잡한 서식이나 그림을 사용하지 않는 경우에는, 에버노트는 정말 비교가 안될 정도임. 가장 좋은 특징은, 1) 모든 작업(심지어 에버노트에서 안되는 작업까지)을 키보드만으로 할 수 있다는 것과, 2) 문서간 링크가 매우 쉽고, 3) html로 바로 export가 된다는 점인듯. git이나 svn도 같이 써서 동기화를 시켜주면 파워가 더더욱 강력해질듯. 이제 에버노트는 거의 스크랩 용도로만 쓰게 될꺼 같음.