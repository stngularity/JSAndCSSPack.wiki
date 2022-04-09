# JS
## Toasts
```html
<button class="btn" id="snow-toast">Snow Toast</button>

<script type="module">
    import {createToast} from "../js/main.js"

    document.getElementById("snow-toast").addEventListener("click", () => {
        createToast({
            position: "top-right",
            text: "Hello",
            autoClose: 2000,
        })
    })
</script>
```
### Arguments
Argument | Type | Required? | Default Value | Options | Description
-------- | ---- | --------- | ------------- | ------- | -----------
`position` | String | N | top-left | top-left, top-center, top-right, bottom-left, bottom-center or bottom-right | A position of the toast
`text` | String | Y | — | — | Toast text content
`autoClose` | Number or false | N | 1000 | — | Time in ms before close toast, false - to not auto close
`canClose` | Boolean | N | true | true or false | Can the user close this toast with a click?
`showProgress` | Boolean | N | true | true or false | Show progress until toast is closed?
`pauseOnHover` | Boolean | N | false | true or false | Pause when hovering over a toast
`pauseOnFocusLoss` | Boolean | N | false | true or false | Pause when focus loss
`onClose` | Function | N | () => {} | — | A function to be run after the toast is closed

## Modal
```html
<button class="btn" id="snow-modal">Snow modal</button>

<script type="module">
    import {Button, createModal} from "../js/main.js";
    document.getElementById("snow-modal").addEventListener("click", () => {
        createModal({
            title: "Hello world!",
            content: "Lorem ipsum dolor sit amet consectetur, adipisicing elit. Numquam pariatur animi, modi similique facilis culpa hic voluptatibus necessitatibus exercitationem placeat quo vitae odio corporis, nihil magni rem libero ducimus asperiores maiores autem! Minus porro voluptatem at ea, unde saepe ullam. Consectetur eos placeat ratione sunt aut molestias ipsa recusandae modi tenetur repudiandae officiis ex eum totam voluptas, reprehenderit, cum porro quo soluta? Corporis id ut, optio vitae illum at nostrum esse aut laudantium rem alias facilis voluptatem quisquam amet provident explicabo. Nisi unde, corporis blanditiis reprehenderit obcaecati sequi voluptatum quae omnis esse vel? Nihil commodi saepe incidunt quae itaque facere.",
            buttons: [
                new Button({text: "Close", id: "close"}),
                new Button({type: "main", text: "OK", id: "ok"})
            ]
        })
    })
</script>
```
### Arguments
#### Button
Argument | Type | Required? | Default Value | Options | Description
-------- | ---- | --------- | ------------- | ------- | -----------
`type` | String | N | default | default, danger, success or main | Type of the button
`text` | String | Y | — | — | Text of the button
`id` | String | Y | — | — | ID of the button
#### Modal
Argument | Type | Required? | Default Value | Options | Description
-------- | ---- | --------- | ------------- | ------- | -----------
`title` | String | Y | "" | — | A title of the modal
`content` | HTML or String | Y | "" | — | A content of the modal
`buttons` | List[Button] | N | [] | — | A buttons of the modal
`animation` | String | N | top-center | top-center, bottom-center, left-center, right-center or opacity | A animation of the modal