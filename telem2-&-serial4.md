
telem2 => /dev/ttyS2
serial4 => /dev/ttyUSB0

telem2 enable 하고 minicom 으로 본 화면

/Users/hyunju1/Desktop/Snapshot.png












-> 센서들 없이 telem 이 수행하는 것을 따라할 수 있게 셋팅되어 있는 텍스트파일을 읽은 모습임

Q1. sudo minicom -D /dev/ttyS2 가 아니라 왜 sudo minicom -D /dev/ttyUSB0 가 이렇게 보이는 지
Q2. sudo minicom -D /dev/ttyS2 는 깨짐 -> 보 레이트 찾기

