Heat is a [Twitch Extension](https://help.twitch.tv/customer/portal/articles/2861187-how-to-use-extensions) for user engagement. It works by routing user clicks on the Twitch video player to the broadcaster as raw coordinate data. This data can be used with [preexisting demos](https://github.com/scottgarner/Heat/wiki/Using-Demos) or to [create new experiences](https://github.com/scottgarner/Heat/wiki/Custom-Experiences).

## Viewer Interface

The front-end interface for viewers is extremely simple. Viewers simply move a small cursor over the live video feed and click. Each click will produce a short animation of acknowledgement and the coordinates of that click will be sent to a back-end server, which will route the data to the broadcaster.

## Broadcaster Interface

### Preset Experiences

A range of [simple presets for Heat](https://heat.j38.net/) are available. By default, these presets point to my Twitch channel, [Scott Made This](https://www.twitch.tv/scottmadethis). To point to a channel of your choosing, use one of the following methods.

1. Clicking the "Browse Overlays" button in the Heat Extension Configuration page on Twitch will automatically append your channel id to the URL.

2. Alternatively, you can manually pass a numeric channel id as part of the query string. For example: `https://heat.j38.net/heatmap/?channel=97032862`

### Custom Experiences

Heat uses a simple websocket-based protocol for routing click data from viewers to the broadcaster. Visit [Custom Experiences](https://github.com/scottgarner/Heat/wiki/Custom-Experiences) to learn more about creating your own custom Heat experiences.

## Other Repositories

* [Main Heat Repository](https://github.com/scottgarner/Heat)