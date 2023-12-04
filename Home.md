Module apod_wallpaper_updater
=============================
Top-level package for APOD Wallpaper.

Sub-modules
-----------
* apod_wallpaper_updater.cli
* apod_wallpaper_updater.wallpaper

Functions
---------

    
`download_img(img: apod_wallpaper_updater.ApodImg) ‑> str`
:   Download the APOD to a temporary file
    
    Args:
        img (ApodImg): The APOD image to download
    
    Returns:
        str: Filepath of the downloaded APOD image

    
`get_apod_img(api_key: str = 'DEMO_KEY', date: datetime.datetime | None = None) ‑> apod_wallpaper_updater.ApodImg | None`
:   Get the URL for the latest APOD.
    
    Args:
        api_key (str): NASA OpenAPI Key
    
    Returns:
        str: Image URL

    
`send_notification(message: str) ‑> None`
:   Send an OS notification with preconfigured settings and a specified message.
    
    Args:
        message (str): The notification message.

    
`update_apod_wallpaper(api_key: str = 'DEMO_KEY', date: datetime.datetime | None = None, notify: bool = True)`
:   Set the desktop wallpaper to the specified APOD.
    
    Args:
        api_key (str): NASA OpenAPI Key
        date (datetime): The specific date image to use (default: today)
        notify (bool): If true, an OS notification will contain image information

Classes
-------

`ApodImg(copyright: str = '', date: str = '', explanation: str = '', hdurl: str = '', media_type: str = '', service_version: str = '', title: str = '', url: str = '')`
:   A class to represent a NASA APOD image reposnse

    ### Class variables

    `copyright: str`
    :   The name of the copyright holder

    `date: str`
    :   The date of the APOD image

    `explanation: str`
    :   The supplied text explanation of the image

    `hdurl: str`
    :   The URL the high-resolution image

    `media_type: str`
    :   The type of media returned ('image' or 'video')

    `service_version: str`
    :   The service version used

    `title: str`
    :   The title of the image

    `url: str`
    :   The URL the low-resolution image

    ### Instance variables

    `file_ext: str`
    :   The file extension of the img