Компонент tRestClient по умолчанию включает опция Convert Response to DOM. Он при этом генерит XML в атрибут Body. И во всех примерах этот body разбирается потом через XPath. А для того чтобы доставать из JSON можно эту опцию снять, но значение нужно брать из другого атрибута - string.
***

![](https://files.slack.com/files-pri/T1Z6HB36J-F4G9UAV0D/pasted_image_at_2017_03_09_10_56_pm.png)