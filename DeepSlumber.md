# Deep Slumber

## 깊은 잠 
![깊은잠](./res/깊은잠.png)


## JPOS3000

```

1. 하드웨어 정보
    -메인 보드 : S3C44B0X(160-QFP)
    -업 보드(for KTC uSD) : AT91 ARM Thumb-based Microcontrollers AT91SAM7X256 100-lead LQFP  
    -통신인터페이스보드: 422/485 B'd
    -pc용 쪽보드(422/485 to 232)

2. 메인보드 부트및 메인프로그램 다운로드    
    부트프로그램 다운로드 - using hw jtag in the test lab or factory 
    메인펌웨어 프로그램 다운로드 - 
        DNW v0.51A 윈도프로그램(dnw.exe)를 실행하고 
        1. Configuration -> 컴포트설정,속도는 115200
        2. Serial Port-> Connect 
        3. 디스펜서의 키패드에서 "설정+5+0000"을 눌러 프로그램 다운로드모드로 진입한다.
        4. dnw의 화면에 1.Flash Write 2.Running 3. Reset 메뉴가 보인다
        5. 1(Flash Write) 을 입력하고,Serial Port-> Transmit를 선택후 파일창에서 JPOS3OOO.bin파일을 선택하여 다운로드를 진행한다
        6. 진행이 끝나면 2(Running)를 입력하면 완료!


3. Released Firmware    
    메인 소스: D:\wj\A.PROJECTS\J.jpos3001
    부트 소스: 소스는 미확인. 다운로드는 장차장또는 마석에서
    컴파일러: CodeWarrior ARM ADS1.2 installed at C:\Program Files\ARM\ADSv1_2 
             CodeWarrior project filename is JPOS3000.mcp
    컴파일러 위치:  \\Jposnas\hw\_wjlee\ARM ADS(ARM Developer Suite) 1.2
    펌웨어 다운로드 by serial communication application dnw.exe in external PC 
    현재릴리즈 버전은 모바일단말기(FM) 대응

4. Old Firmware(밴사별 IC-CARD 릴리즈 버전)    
    입사전 오리지널 펌웨어 소스: D:\wj\JPOS3000\이전버전  
    입사후 약간 수정된 펌웨어 소스: D:\wj\A.PROJECTS\J.jpos3000.ic.version 

5. jpos3000-KTC인증받은 uSD카드 업보드
    KTC인증관련 작업 디렉토리: D:\wj\JPOS3000 (이용민이사님)
    메인 소스 : JPOS3000\uSD_Ver39_Rtc_인증버전
        - 이폴더에 컴파일 결과물이 없다!
        - 부트로더 ? 
        - refer to \\Jposnas\hw\_Lym\__JPOS_3000\ATBoot1SRamFlash2000V50 
        - 시리얼통신 다운로드툴 ? 
        - 컴파일및 기타 정보 미확인 AT91SAM7X256.h,AT91SAM7X256.inc
    생산용실행파일: ? how to download ? 지금은 오리지널 JPOS3000 충전기를 생산하지 않는다.
    컴파일러및 마이컴( 미관리 대상, 이용민 이사님/장차장 문의해 봐야)
    [확인]\\Jposnas\hw\_Lym\__JPOS_3000\ATBoot1SRamFlash2000V50\BootBodyF2F
    AT91SAM7X256.h,AT91SAM7X256.inc 

```
## JPOS3000 uSD 인증서 갱신(uSD메모리 8Gbyts -> 1Gbytes로 변경예정)
- uSD를 PC에 연결하여 인식후에 아래의 내용을 확인
    - SDINFO.SYS
    - SDNFC.SYS
    - SDSE.SYS
    - JPOS.SET : 직접 만들어서 기물번호 적어둔다(예, 00240012)

- ktc에서 제공받은 JuUGI_Flash.exe를 실행시키다.
    - 사용자ID에 '1',사용자PS에 '1'을 각각입력후 '발급기능접근'버튼을 누른다.(생략 해도 무방)
    - 'uSD연결' 버튼을 누른다
    - 'DV인증서' 버튼옆에 있는 '읽기' 버튼을 누른다.
    - 파일선택창에서 **적절한 인증서**를 선택한다.
        - jpos3000인경우 인증서:[2019_04_30_10_49_10][[KTC01_JWData_010016_900101-KTC01_JWData_010016_900101]]certs.dat
    - '현재날자'와 'CheckSum'에 내용이 들어오면 옆에 있는 '갱신'버튼을 눌러서 인증서 갱신 성공여부를 확인한다. 
    - 성공적으로 갱신된후 'uSD해제'버튼을 눌르고 uSD를 리더기에서 빼 내도록 한다

- http://otp.ktc.re.kr/ 에 접속하여 '기물번호/SD카드연결' 바로가기를 누르고 '+기물추가'를 눌러 등록해 준다

- refer to D:\wj\A.PROJECTS\KTC OTP\


## JPOS3000 업보드 

    업보드 정보
    AT91SAM7X256 (코어: arm7tdmi 32bit RISC Architecture,시리즈: SAM7X/XC,메모리 256Kb/64kb)
    spi모드로 하드웨어적으로 uSD와 연결
    미디어에 있는 FAT 계열 파티션을 읽는 라이브러리사용 FatFs(ChaN) 
    소스: ff.c, ff.h, ffconf.h, diskio.h
    SW는 AT91SAM7X256용 펌웨어로, SD 카드(FatFs) + RTC(DS1307) + KISA SHA-256 + SDSE 인증 모듈이 핵심입니다.

- 소스: D:\wj\JPOS3000\uSD_Ver39_Rtc_인증버전
- 소스 상에 컴파일 결과물 실행파일(bin,hex,map file등)이 없다, 컴파일러(Keil,IAR,)는 ?
- IDE/프로젝트 루트의 _AT7xOrg.prj — Keil µVision 형식 프로젝트(Signature=UE Proj: v.1)


## How to Debug/Maintenance Regacy JPOS3000 FW

```

A. 하드웨어 구성에 대한 이해
    -메인보드+업보드(uSD카드)
    -통신보드(External Interface Board) : 
        (mainA[rxA.txA,txEnablA]+mainB[rxB,txB,txEnablB]) -> rs485/422 Transceivers x2 ->rs422A,rs422B,rs485(x) 

    -쪽보드(485/232컨버터 폴링방식의 마스터용),232/USB 컨버터,개발용 PC

B. 펌웨어 유지보수
    위와 같이 하드웨어 구성이 되었으면  
        1. 개발용 PC에서 dnw.exe을 실행해 연결한다
            - 디스펜서의 통신보드상에 해당메인보드의 ISP_A또는B 포트에 시리얼케이블을 연결한다(펌웨어업데이트용)
                현재 PC에서는 COM3,1152OO 셋팅, 디스펜서에서 설정+5+0000 눌러 Flash Write 메뉴가 나오면 정상 
        2. 가상머신(VMware)에서 장위포스시리얼통신버전(Z:\vm-win7shared\ZJPOSCOMM_SD_V1.0)를 열고 디스펜서와 포스와의 시리얼통신을 확인한다.
            - 포스설정프로그램의 콤포트와 보레이트(19200)확인,JPOS3000의 보레이트확인 
            - 또는 윈도11에서 D:\wj\vm-win7shared\ZJPOSCOMM_SD_V1.0 직접실행해도
        3. 디스펜서의 펌웨어 로그내용을 보려면 '업보드'에 시리얼통신라인을 연결후 테라텀으로 확인한다
            - 디버깅 로그모드진입을 하려면  'P'->'U' 을 눌러준다.
        4. 펌웨어소스는 CodeWarrior 프로젝트파일(jpos3000.mcp)을 열어 컴파일을 한다.    

    현재 PC에서 시리얼 설정상황
        DNW  - COM3
        로그 모니터링 - COM4
        VMware - Serial Port2 - using COM6
            Z:\vm-win7shared\ZJPOSCOMM_SD_V1.0\설정프로그램 COM2,19200
```

## JPOS3000-Kiosk
```
1. board information
    기존에 디스펜서에 사용중인 Main B'd: S3C44B0X(160-QFP)
    기존에 디스펜서에 적용중인 업보드(for KTC uSD): AT91 ARM Thumb-based Microcontrollers AT91SAM7X256 100-lead LQFP
    기존에 디스펜서에 사용중인 통신보드(422/485보드)

    키오스크에서 추가된 Interface B'd: High-Performance Cortex-M7 SAMe70n21b 100-lead LQFP
        - 프린터와카드리더기,QR리더기가 연결되어 있고 디스펜서와 485통신을 한다
    키오스크에서 추가된 Touch B'd: Intel Bay trail Soc Chipset INX-N29 Motherboard

2. 키오스크 인터페이스(버퍼)보드 부트로더및 펌웨어
    1-1. 부트 다운로드: using atmel sam-ice with Sam70BootJPos_buffer
        실행방법:
           PC에서 Atmel SAM-ICE와 Atmel Studio 7.0 이용하여 다운로드
        실행파일: Sam70Boot.bin 혹은 Sam79BootJos_bufer.bin 미확인
        소스위치:D:\wj\A.PROJECTS\jpos5000\Sam70BootJPosV1.3_Com3_ID2_Buffer\Sam70Boot\Debug
    1-2. 펌웨어 다운로드:using SAmUploaderV40.exe in the Kiosk          
        실행방법:
            키오스크에서 c:\AryaStark\MainBdupdate\SAmUploaderV40.exe 실행
        실행파일:J5000Buffer.bin(사용중),J5000Buffer-PR.bin(버퍼늘린버전,미적용)
        소스위치:D:\wj\A.PROJECTS\J.jpos5000.buffer\J5000Buffer\Debug

3. 키오스크 충전기보드 부트및 펌웨어
    A0. 
        충전기메인보드에 별도의 부트를 먼저다운로드 하는 이유는 키오스크에서 SamUploaderV40.exe를 이용해
        펌웨어를 다운로드 하기 위함. 
        부트없이 기존처럼 그냥 펌웨어를 통신보드를 통해 다운로드해서 사용해도 무관.
    A1. Boot download: BootLoader.bin downloading by dnw.exe(press 1 and then 2) 
        실행방법:
            노트북에서 통신보드로 시리얼연결후 dnw.exe사용 
        실행파일:
            BootLoader.bin 
        소스위치: 
            D:\wj\A.PROJECTS\jpos3000-Kiosk\S3C44B0X_Boot_Ver15_MPr10004_80004\Boot_Job\JPos3000_BootF_Data\Release 
    A2. Application download: using SAmUploaderV40.exe in the Kiosk
        실행방법:
            키오스크에서 c:\AryaStark\MainBdupdate\SAmUploaderV40.exe
        실행파일:
            JPOS3000_210808_SD.bin : SD카드사용하는 버전
            JPOS3000_210808_NoSD.bin : SD카드사용안하는 버전
        소스위치: 
            D:\wj\A.PROJECTS\J.jpos3000.kiosk.main\JPOS3000_Data\Release
            기존의 3000펌웨어에서 키오스크3000펌웨어는 시리얼통신처리부분이 완전히 바뀌었다
        설정변경:
            설정+2에서 디스펜서모드를 V10->장위통신모드로 변경한다.

    B1. 이전방법으로 펌웨어 다운로드
        JPOS3000과 동일하게 dnw.exe로 통신보드에 시리얼 연결하여 아래 펌웨어중 한개를 다운로드한다
            JPOS3000_210808_SD.bin : SD카드사용하는 버전
            JPOS3000_210808_NoSD.bin : SD카드사용안하는 버전
        설정변경
            설정+2에서 디스펜서모드 V10->장위통신모드로 변경한다.

4. 키오스크 터치보드      
    Touch B'd: Intel Bay trail Soc Chipset INX-N29 Motherboard
    운영체제: Windows 10 Enterprise LTSC   
    컴파일러: gcc-6.3.0 + SDL2-2.0.7/i686-w64-mingw32
    jpos3000키오스크와 jpos5000일체형 터치보드 소프트웨어(공용)

    실행파일위치:
        D:\wj\Gnomeregan\J.odt\release\main.exe   

5. jpos3000-KTC인증
    uSD카드사용하기위한 업보드는 기존과 동일

```
## JPOS5000

1. [메인보드](./res/jpos5000main.jpg)

1. [인터페이스보드](./res/jpos5000int.jpg)

1. 보드 정보

    |보드|정보|
    |---|---|
    |**유량계 메인보드** | High-Performance Cortex-M7 SAMe70n21b 100-lead LQFP
    |**인터페이스 보드** |High-Performance Cortex-M7 SAMe70n21b 100-lead LQFP
    |**터치 마더보드**  |Intel Bay trail Soc Chipset INX-N29 Motherboard

2. 유량계 메인보드 부트로더및 메인코드

    |**부트로더** | Download by using atmel sam-ice with Sam70BootJPos_main|
    |---|---|
    |실행파일 | Sam70Boot.bin,Sam70Boot_main.bin ?
    |위치 | D:\wj\A.PROJECTS\jpos5000\Sam70BootJPosV1.3_485_ID1_Main\Sam70Boot\Debug
    |오리진 | \\\Jposnas\hw\_Lym\_JobSync\_SamBoot\Sam70BootJPosV1.3_485_ID1

    |**메인코드** | Download by using SAmUploaderV40.exe in the Kiosk|
    |---|---|
    |실행파일 |flowmeter-ads1118.bin
    |위치 | D:\wj\A.PROJECTS\J.jpos5000.main.ads1118\flowmeter\Release

3. 버퍼보드 부트및 버퍼코드(키오스크와 동일)

    | 부트로더 | Download using atmel sam-ice with Sam70BootJPos_buffer|
    |---|---|
    |실행파일 | Sam70Boot.bin,Sam79BootJos_bufer.bin 확인요망?
    |위치 | D:\wj\A.PROJECTS\jpos5000\Sam70BootJPosV1.3_Com3_ID2_Buffer\Sam70Boot\Debug
    |오리진 | \\\Jposnas\hw\_Lym\_JobSync\_SamBoot\Sam70BootJPosV1.3_Com3_ID2

    |버퍼코드 |  Download using SAmUploaderV40.exe in the jpos5000 touch screen|
    |---|---|
    |실행파일 | J5000Buffer.bin,J5000Buffer-PR.bin
    |위치 | D:\wj\A.PROJECTS\J.jpos5000.buffer\J5000Buffer\Debug

4. Touch B'd App

    |항목|내용
    |---|---|
    |위치 | D:\wj\Gnomeregan\J.odt
    |테스트 | xcopy release\mainU.exe "\\odt01\AryaStark\odt\release" /y

5. KTC인증 관련자료

    - 위치: D:\wj\vm-win7shared\KTC_JPOS5000소프트인증완료프로그램     


6. KTC uSD 기물추가및 등록및 인증서 갱신

    uSD 정보 업데이트 소프트웨어 활용 가이드.pptx 참조해야

    1. 주유기 전원 오프후 온시
        화면에 주유기 인증서 버전을 디스플레이 창을 통해 확인할 수 있어야 한다
            (예) 동화는 0003, 소모는 000004, 다쓰노는 0005, 이엔이는 000006,  
        장위는 000011(제조사 아이디)로 표기된다

    2. ktc에서 공급받은 uSD를 사용하려면 먼저 http://otp.ktc.re.kr/ 사이트에서 등록을 해주어야한다.
        id=j******2 pw=******4
        '기물번호/SD카드연결' 항목의 바로가기를 눌러 기물추가를 아래와 같이 해주어야 한다
            uSD 일련번호: 220209092(고유 번호)
            기물번호: 00250004(주유기 고유번호)
            종류: LPG충전기
            펌웨어: 장위데이터 LPG v.010031(JPOS3000용)
            펌웨어: 장위데이터 LPG v.010016(JPOS5000용)
    3. uSD카드를 pc에 연결 			

    4. uSD카드에 인증서를 쓰기 위해서는 JuUGi_Flash.exe를 사용한다	
        인증서 파일은 \\jposnas\AS\프로그램_KIOSK\JPOS5000 uSD Card KTC인증서 디렉토리에 있다
        인증서 파일(JPOS5000)은 [2021_05_31_19_09_11][[KTC01_LPG_JWData_010031_900101-KTC01_LPG_JWData_010031_900101]]certs.dat
        인증서 파일을 uSD카드에 쓰기 위해서는 JuUGi_Flash.exe를 실행하고 uSD카드를 선택하고 인증서 파일을 선택하여 쓰기를 한다
        - JuUGi_Flash.exe실행후 사용자ID와 사용자PS에 1을 입력후 '발급기능 접근' 버튼을 누른다
        - 'uSD 연결' 버튼을 누른다.(연결실패시 'SDGetList 수행실패'라는 로그가 나타난다 )
        - 'DV 인증서(NEW) 아래에 있는 '읽기'버튼을 누른다. 여기서 적절한 인증서(\\jposnas\AS\프로그램_KIOSK\JPOS5000 uSD Card KTC인증서) 를 선택해주어야 한다.  
            (example) [2019_04_30_10_49_10][[KTC01_JWData_010016_900101-KTC01_JWData_010016_900101]]certs.dat
        - '갱신'버튼을 눌러 인증서를 갱신한다('인증서 갱신 성공' 이라는 문구가 나와야 한다)
    5. uSD 카드를 pc에서 읽어보면 SDINFO.SYS,SDNFC.SYS,SDSE.SYS 파일이 보인다

        인증서파일도 보인다(x)
        처음으로 KTC에서 uSD를 구매하면 위의 3개 파일(SDINFO.SYS,SDNFC.SYS,SDSE.SYS)이 디폴트로 들어있다(확인해야!)
        마지막으로 JPOS.SET 파일을 만들고 기물번호 '00210416'을 입력하고 저장해야 한다.(JPOS3000,JPOS5000 공통?)



## Arya How to Compile and Execute

```
on the Command Prompt
D:\wj\Gnomeregan\J.odt>setenv
D:\wj\Gnomeregan\J.odt>make clean_all
D:\wj\Gnomeregan\J.odt>make 
실행파일은 D:\wj\Gnomeregan\J.odt\release\main.exe
업데이트 파일은 D:\wj\Gnomeregan\J.odt\release\mainU.exe

1호기에 mainU.exe를 카피하고, 1호기 재실행
xcopy mainU.exe "\\odt01\Aryastark\release" /y

```
## GSC Project SW

- GSC ODT표준 DLL 자료: D:\wj\DOCU\GS
- 소스 위치: D:\wj\A19-JDS\
    - StdCtlODT_JDS.dll
    - jwd.dll 
        - pthreadGC2.dll
        - libgcc_s_dw2-1.dll

- GSC ODT표준 DLL: D:\wj\A19-JDS\GSC4StdODT_DLL\SteCtlODT_JDS\bin\Debug\StdCtlODT_JDS.dll
    - Targeting .NET Framework 4.5 on Win32
    - The GSC4StdODT_DLL dirctory is a C# DLL project that uses the jwd.dll created in the J.JWD directory 
    - use StdCtlODT_JDS.dll Library only. ohters StdCtlODT_DHP,StdCtlODT_SMO,StdCtlODT_TSN are for another vender

- 장위 아리아 소스 DLL: D:\wj\A19-JDS\J.JWD
    - J.JWD dirctory is a project that creates dll with gcc
    - after excuting 'setenv.bat', excute 'build.bat'

- D:\wj\A19-JDS\Apps\AryaPlayer : only test and consider later
- D:\wj\A19-JDS\Apps\AryaRunner : test and consider later   
- D:\wj\A19-JDS\Apps\AryaUI : only test   
- D:\wj\A19-JDS\Apps\DispenserConfig : used in GSC config    

## GSC Project KTC(한국기계전기전자시험연구소) 고려 사항

시동시 소프트웨어 식별 번호와 체크섬 화면상에서 확인 필요

|디스플레이|식별번호/확인|
|---|---|        
|유량계 FW |JPOS5000A0010031
|유량계 HASH |b439c5
|유량계 제조사 |000011
|유량계 uSD |181802438
|유량계 연결상태  |정상
|유량계 무결성 |성공  

<!-- ### Input form in markdown -->

<!-- 아이디 <input type="text"  name="name"  />
비밀번호 <input type="password"  name="password" />
제출 <input type="submit" value="제출"/> -->

## JPOS4000 [PCB Board](./res/jpos4000board.png)

## JPOS4000_User_Board Review

| Component | Pins | Detail | Interface |
|---------|------|---------|-----------|
| JTAG | 8pin | programming | - |
| ext nozzle sw | - | external input | Input |
| buzzer | - | buz | Output |
| EEPROM | - | AT24C512 | I2C |
| LED | - | 12V/5V/3V | Power |
| RS232 debug | 3pin | [RX, TX, GND] | UART PD25/26 |
| Keypad | 8pin | [Key0, 1, 2, 3, 5VCC, GND, GND, GND] | key input |
| DISPENSER main | 3pin | [D+, D-, GND] | 485 UART PA5/4 |
| POS 485/422 | 6pin | [A, B, A, B, 5VCC, GND] | 485/422 UART PB0/1 |
| VFD display | 10pin | [DSIN, DCLK, DSTB, DBLK, 12VCC, 5VCC, GND...] | x2 parallel conn |
| gLcd | 20pin | [glDB0~7, RS, CS1, CS2, RST, R/W, E, 5VCC, GND] | LCD interface | 




## JPOS4000_User_Board Connecter Review

| 위치 | 커넥터 | 인터페이스 / 핀 수 | 기능 및 비고 |
|---|---|---|---|
| 좌상 (Upper Left) | J15 | VFD1, 10핀 | VFD1 연결 |
| 좌상 (Upper Left) | J16 | gLCD, 10핀 | LCD 연결 |
| 좌상 (Upper Left) | J14 | VFD2, 10핀 | VFD2 연결 |
| 우상 (Upper Right) | J17 | Key In, 8핀 | 키패드 연결 |
| 우상 (Upper Right) | J10 | RS-485, 4핀 | 메인보드 연결 |
| 우상 (Upper Right) | JP2 | 점퍼, 2핀 | Erase 옵션 |
| 우 (Right Side) | J2 | 프린터, 4핀 | 프린터 연결 |
| 우 (Right Side) | J18 | RS-485, 5핀 | 옆 호기 연결 |
| 우 (Right Side) | J19 | RS-485, 5핀 | 옆 호기 연결 |
| 우 (Right Side) | JP4 | 점퍼, 3핀 | 485A 옵션 |
| 좌 (Left Side) | — | — | 기재된 내용 없음 |
| 아래 (Bottom) | J9 | 12V, 2핀 | 전원 입력 |
| 아래 (Bottom) | J8 | Nozzle, 3핀 | 노즐 스위치 연결 |
| 아래 (Bottom) | J1 | RX/TX, 5핀 | 예비 |
| 아래 (Bottom) | J4 | RX/TX, 3핀 | 예비 |
| 아래 (Bottom) | JP5 | 점퍼, 3핀 | 485B 옵션 |

> 참고: 향후에 카드리더기사용을 위한 UART 포트및 커넥터 리뷰해야!


## JPOS4000 Block Diagram
```mermaid
graph BT;
    DIS["Dispenser Mainboard<br/>SAM70"] <--> |nc| BUF["Interfaceboard not required"]
    BUF <--> |nc| LB["jpos4000 user board<br/>SAM70"]
    DIS <--> |rs485| LB
    LB <--> |8pin| Q["Keypad"]
    LB <--> |10pin| W["gLCD"]
    LB <--> |10pin x2| E["VFD1/VFD2"]
    LB <--> |3pin| V["Nozzle SW"]
    LB <--> |rs232| w["Debug"]
    LB <--> |"rs232/a,b,a,b,5vcc,gnd"| R485["485 2Line"]
    R485 <--> |"rs485/a,b,gnd"| T["External SC+<br/>포스 PC"]
    R485 <--> |"rs485/a,b,gnd"| U["Other Dispenser<br/>jpos4000 user board<br/>SAM70"]
```
## JPOS4000 [WireHarness](./Jpos4000.md)


## JPOS4000 Function Key
- 설정
    - 1. 일반설정
    - 2. 시스템설정
    - 9. 버전확인

- 설정+3 (1003): 데이터설정 :: JPOS3000과 동일하게
	- 미전송건수: 수정가능하게
	- 전송큐번호: 수정가능하게
	- 저장큐번호: 수정가능하게 
	
- 설정+4 (4001): 
	- 유량보정값: 사용
	- 유량계보정값: 미사용
	- ConterBox내 온도: 사용
	- BatteryVolt: 미사용
	- LM60센서보정: 미사용
	- 홀센서사용여부: 사용
	- Default Code: 미사용
	
- 설정+5 :  Test Mode : 전체 미사용
	- 1. IC Card 상태
	- 2. Printer Test
	- 3. Setup Print

> 설정+5+0000 :펌웨어 업데이트 미사용    
	
- 설정+6+비번+IDX: 
	- 토탈변경: 사용 

- 설정+7+비번+IDX : 
	- 토탈클리어: 사용

- 설정+8+비번: 
	- ADJ변경: 사용
    - 기존 '+' 공백4자리 'g' ---> 언더바(공백4자리)로 변경
	- 실제입력시 1003이면 Setup.Adj=3
    - 실제입력시 900이면 Setup..Adj=-100

## JPOS3000/4000(SKPOS Mode)+QPos(큐맨텍) 충전후 
- --> AQ 허가요청
- <-- AP 허가
- --> ACK
- ...
- --> PP
- <-- ACK 
- --> PP
- <-- ACK 
- ...
- --> LK
- --> LK
- --> LK
- <-- ACK
- ...
- <-- ENQ
- --> ACK
- <-- ENQ
- --> ACK
- ...
- <-- TQ  트랜젝션 요청
- --> ACK
- --> TR  판매데이터 전송
- <-- ACK
- <-- CQ   누적 요청
- --> ACK
- --> CT   누적값
- <-- ACK
- ...
- <-- ENQ
- --> ACK



## JPOS3000 485 Block 
```mermaid

graph LR;
    A1[JPOS3000 1호기]
    A2[JPOS3000 2호기]
    A3[JPOS3000 3호기]
    A4[JPOS3000 4호기]
    A5[JPOS3000 5호기]
    A6[JPOS3000 6호기]

    C1[485/422통신보드#1]
    C2[485/422통신보드#2]
    C3[485/422통신보드#3]
    LINE[485라인\n 2선식]
    DONGLE[422/232]
    PC[JW POS]
    A1 <--> C1 <--> LINE 
    A2 <--> C1
    A3 <--> C2 <--> LINE
    A4 <--> C2 
    A5 <--> C3 <--> LINE
    A6 <--> C3
    C1 <--> DONGLE <--> PC
    
```

## 485통신

- 2선(차등) 반이중방식(하나의 선로를 공유하지만, 다중포인트 통신 최소32개 연결)
- SN65176BDR(차동버스트랜시버) 
    - output,out_en(DE)
    - input,!in_en(!RE)
    - A
    - B
    DE,!RE 같이연결하여  1이면 출력, 0이면 입력

- 1호기 tx/rx - 485 - a/b 
- 2호기 tx/rx - 485 - a/b  

```mermaid
graph LR;
    C0[SN65176BDR]
    C1[SN65176BDR]
    A[1호기 TX/RX] <-->|"TX/RX,DE"| C0 <--> |a/b| C[A/B 485 3선 반이중통신]
    B[2호기 TX/RX] <-->|"TX/RX,DE"| C1 <--> |c/d| C
```    

### jpos3000 
at91sam메인보드 <-> 빨간색통신보드:422보드 <-> 422/232쪽보드 <-> 장위포스

- 1호기 tx/rx - 422(출력) - a/b 
- 2호기 tx/rx - 422(입력) - c/d  

- *422/232쪽보드*(in:a/b/c/d,out 2,3,5,8 @rs232-db9) 12345/6789 에서 2(rx),3(tx),5(gnd),8(cts:clear to send,0이어야 전송) 
- 빨간색통신보드는 정말로 422로 셋팅되어 있나?

- at91sam메인보드 <-> [녹색통신보드:485보드] <--a/d--> [Smart Controller] <-> 큐맨텍포스


### jpos3000 kiosk
at91sam메인보드 <-> [녹색통신보드:485보드]
- 1호기 tx/rx - 485 - a/b 
- 2호기 tx/rx - 485 - c/d  

### jpos4000 inboard 485/422
- same70n21보드  <--a/b--> [Smart Controller] <-> 큐맨텍포스



<script type="module">
  import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs';
  mermaid.initialize({ startOnLoad: false });
  await mermaid.run({
    querySelector: '.language-mermaid',
  });
</script>