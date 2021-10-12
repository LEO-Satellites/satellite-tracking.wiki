Welcome to the satellite-tracking wiki!

In May 2019, Starlink, a subsidiary of SpaceX, launched their first batch of 60 LEOsats. Due to their very low orbits following launch and their clustering in ‘trains’, the Starlink LEOsats appeared extremely bright in the night sky (V<2). Starlink, via an application submitted by SpaceX, has received approval by the US FCC (Federal Communications Commission) to have 12,000 Starlink LEO communication satellites in orbit. SpaceX have since applied to the international radio-frequency regulator for a further 30,000 Starlink LEO communication satellites to be placed in low orbit (328km to 580km). In conjunction to this, other LEOsat operators are planning their own networks (e.g. OneWeb, Amazon Kuiper, Boing, India AstroTech, and Samsung) potentially placing the number of satellites in low Earth orbit at over 100,000. 

The satellite tracking script written in Python is to help both professional and amateur astronomers plan observations of LEOsats. The original core code, to determine the satellite sky positions from the supplemental TLEs (written by Ángel Otarola) as been used to plan observations on professional telescopes, obtaining published results ([Tregloan-Reed, J., et al. 2020, A&A, 637, L1](https://www.aanda.org/articles/aa/full_html/2020/05/aa37958-20/aa37958-20.html); [Tregloan-Reed, J., et al. 2021, A&A, 647, A54](https://www.aanda.org/articles/aa/full_html/2021/03/aa39364-20/aa39364-20.html)) of the Starlink Darksat (STARLINK-1130).

The code works by providing the time and coordinates of all visible LEOsats from a given location for a particular evening or morning twilight. The code first downloads the latest operator specific supplemental TLE (Two-Line-Elements) from [Celestrak](https://celestrak.com/NORAD/elements/supplemental/) after which, it uses the [pyorbital](https://github.com/pytroll/pyorbital) package to calculate the satellites ephemerides. 

The setup parameters are set in the configuration file (track.ini) and allow users to select their observatory from those listed in constants.py (users are free to add their own favourite location and/or observatory to constants.py), the date (year, month, day) in UTC, the time iteration length to calculate the satellite position (in seconds), morning or evening twilight, LEOsat operator, minimum satellite elevation, to be considered visible (0 degrees is the horizon, and 90 degrees is local Zenith) and finally the start and end solar elevation to window to calculate (in degrees from local zenith: 90 degrees is the horizon).

After completion the code will produce three files given in the Output directory, which is created in the same directory as the code.
1. The first file is the downloaded TLE file. Because the TLEs are updated every eight hours, the locally saved copy allows for historical reference. The file naming convention is tle_operator_year_month_day_hour_minute_second.txt, where the date and time is when the file was downloaded from Celestrak and operator is satellite operator name (e.g. Starlink or Oneweb). 
2. The second file is the visibility file. This lists in date-time order all the satellites visible form the given observatory in the track.ini file. This includes the longitude and latitude of the satellite's footprint (Nadir), its azimuth and elevation from the observing location, orbital height, Right accession (RA), declination (DEC) and angular velocity along with the coordinates of the Sun. The file naming convention is visible-operator_observatory_year_month_day_twilight.txt where twilight is either morning or evening.
3. The third file is a truncated version of the visibility file, to aid planning observations. The visibility file contains multiple entries of each satellite following its path across the sky. The observing file selects just one of the entries at random and provides the date, time, RA and DEC in date-time order. The file naming convention is observing-details-operator_observatory_year_month_day_twilight.txt



This software is open source and we welcome community involvement. Any and all questions and/or comments are welcome. Please feel free to contact any of the developers below:

Jeremy Tregloan-Reed, Universidad de Atacama: jeremy.tregloan-reed@uda.cl

Edgar Ortiz, Universidad de Antofagasta: ed.ortizm@gmail.com


