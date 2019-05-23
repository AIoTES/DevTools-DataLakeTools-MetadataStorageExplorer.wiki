# Metadata storage API 
In order for certain analytics methods to perform, a training phase needs first to occur. During training, training data are used in order to build a model describing the data, with respect to the desired analytics task. This model can later be used to analyse new data. As an example, in order to classify an input record as being an outlier or not, a certain threshold may be needed beforehand, so that the record values can be compared with it and the decision be made. This threshold is computed by a previous training phase, where a set of records is provided, along with their characterization as outliers or not.

The purpose of the analytics metadata storage is to store such thresholds, models, weights, features, etc. which are produced during training the various analytics methods available. Training processes usually involve large volumes of training data, and are usually timeconsuming. Storing the produced models allows the analytics methods to quickly retrieve
them when needed.

The following table summarizes the web service information needed to access the analytics metadata storage sub-services.

| Attribute | Value |
| -------- | -------- |
| Base URL     | /api     |
| Headers      | Content-Type: application/json     |
| Sub-services |  Create a model  	<br /> Get a model <br /> Get all models <br /> Edit a model <br /> Delete a model |

Each supported sub-service is described in detail below

<table>
<thead>
    <tr>
        <th>Create a model</th>
    </tr>
    <tr>
        <th>POST /models</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Creates a new analytics model in the metadata storage. This is implicitly called when training a data analytics method.</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre> <code>
{ 
    "type": "object", 
    "properties": { 
        "modelID": { 
            "type": "string", 
            "description": "A unique ID for the model." 
        }, 
        "modelParams": { 
            "type": "object", 
            "description": "The model parameters." 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{
    "modelID": "arimaModel_1",
    "modelParams": {
        "arParams": [1.5, 0.3, 0.7, 0.1],
        "maParams": [0.2, 0.3, 0.1, 0.1]
    }
}

                                        </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    "type": "object", 
    "properties": { 
        "message": { 
            "type": "string", 
            "description": "A success or error message." 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{
    "message": "The model was created successfully."
}
                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>


<table>
<thead>
    <tr>
        <th>Get a model</th>
    </tr>
    <tr>
        <th>GET /models/{model_id}</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Returns the stored parameters for an requested model.</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre> <code>
{ 
    "type": "object", 
    "properties": { 
        "modelID": { 
            "type": "string", 
            "description": "The unique ID of the model to retrieve." 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{
    "modelID": "arimaModel_1"
}

                                        </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    "type": "object", 
    "properties": { 
        "modelID": { 
            "type": "string", 
            "description": "The model's unique ID." 
        }, 
        "modelParams": { 
            "type": "object", 
            "description": "The model parameters." 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "modelID": "arimaModel_1", 
    "modelParams": { 
        "arParams": [1.5, 0.3, 0.7, 0.1], 
        "maParams": [0.2, 0.3, 0.1, 0.1] 
    } 
}
                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>


<table>
<thead>
    <tr>
        <th>Edit a model</th>
    </tr>
    <tr>
        <th>PUT /models</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Edits an existing model in the metadata storage.</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre> <code>
{ 
    "type": "object", 
    "properties": { 
        "modelID": { 
            "type": "string", 
            "description": "The model's unique ID." 
        }, 
        "modelParams": { 
            "type": "object", 
            "description": "The new model parameters." 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "modelID": "arimaModel_1", 
    "modelParams": { 
        "arParams": [1.7, 0.4, 0.7, 0.1], 
        "maParams": [0.5, 0.3, 0.1, 0.1] 
    } 
}

                                        </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    type": "object", 
    "properties": { 
        "modelID": { 
            "type": "string", 
            "description": "The model's unique ID." 
        }, 
        "modelParams": {
            "type": "object", 
            "description": "The updated model parameters." 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "modelID": "arimaModel_1", 
    "modelParams": { 
        "arParams": [1.7, 0.4, 0.7, 0.1], 
        "maParams": [0.5, 0.3, 0.1, 0.1] 
    } 
}
                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>



<table>
<thead>
    <tr>
        <th>Delete a model</th>
    </tr>
    <tr>
        <th>DELETE /models/{model_id}</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Deletes a model from the metadata storage.</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre> <code>
{ 
    "type": "object", 
    "properties": { 
        "modelID": { 
            "type": "string", 
            "description": "The unique ID of the model to delete." 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{
    "modelID": "arimaModel_1"
}

                                        </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    "type": "object", 
    "properties": { 
        "message": { 
            "type": "string", 
            "description": "A success or error message." 
        } 
    }
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{
    "message": "The model was deleted successfully."
}
                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>