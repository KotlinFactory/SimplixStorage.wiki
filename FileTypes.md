# File-Types

## Json:
Json is quite common file type for configuration/storage files, it is rather fast, but failry hard to read as a human.
<br>
<br>
## Yaml
Yaml is not as fast as Json but way easier to read, which is why Most minecraft plugins rely on it as their configuration file (mostly <code>config.yml</code>).
<br>
<br>
## Toml
Toml is a compromise between the readybility of Yaml and the performance of Json, thus being a quite good way to go.
<br>
<br>
## CSV
CSV(Comma Seperated Values) is more like a table, thus being practically unreadable. The good thing about CSV is that it is very well suited for storing Data and a lot of programs (like for example MS Excel) can read it.
<br>
<br>
## LightningFile
LightningFile is our own implementation of a config file format. It has quite good performance (about as fast as Json) but is way more readable.
<br>
<br>
## Config Versions
Yaml and LightningFile have an additional Config-Version of them implemented with some additional features, like headers and footers.