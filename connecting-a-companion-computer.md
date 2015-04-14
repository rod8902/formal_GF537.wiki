툴체인 환경변수 관련 에러 
-> src/Firmware/makefiles/toolchain_gnu-arm-eabi.mk 파일에서 절대경로로 수정






외부와 통신할 때 telem2, serial4 사용가능
serial4로 콘솔과 연결(minicom 등으로 통신 확인 용),
telem2로 두 mcu 연결


/dev/ttyS2 TELEM2(USART2)
SYS_COMPANION 921600 baud rate

/src/Firmware/src/modules/systemlib/system_params.c
99 line

/**
* Companion computer interface
*
* Configures the baud rate of the companion computer interface.
* Set to zero to disable, set to 921600 to enable.
* CURRENTLY ONLY SUPPORTS 921600 BAUD! Use extras.txt for
* other baud rates.
*
* @min 0
* @max 921600
* @group System
*/
PARAM_DEFINE_INT32(SYS_COMPANION, 0);

<수정>
PARAM_DEFINE_INT32(SYS_COMPANION, 0); -> PARAM_DEFINE_INT32(SYS_COMPANION, 921600);




http://pixhawk.org/dev/companion_link
http://pixhawk.org/dev/parameters
