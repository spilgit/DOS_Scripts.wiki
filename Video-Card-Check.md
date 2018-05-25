:: Script By: Matt Farrow (matt.farrow@ohi.net)
:: Need to check video card drivers and what type from what computer 
::
::
@echo off
:: check if 64 Processor
echo %PROCESSOR_ARCHITECTURE%
wmic os get osarchitecture
:: get serial number as well of PC 
wmic bios get serialnumber
:: get name of Type of product
wmic csproduct get name
:: Free space
wmic logicaldisk where "DeviceID='C:'" get FreeSpace
:: Get CPU percent to see why it is slowing down
wmic cpu get loadpercentage
:: Get name of Video Card
wmic path win32_VideoController get name
:: And Driver Version of Video Card 
wmic path win32_VideoController get driverVersion
:: NOTE- please use full software instead of minimum drivers because you won't get 
:: enough speed to do it 
