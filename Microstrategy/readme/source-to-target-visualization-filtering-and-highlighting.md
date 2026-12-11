# Source-to-Target Visualization Filtering and Highlighting

#### Overview

After adding visualizations to a dashboard, you can designate one visualization as the Source and use it to **filter** or **highlight** data in other visualizations, which become the Targets. Target visualizations display or highlight only the data that also appears in the Source.&#x20;

Starting with VitaraCharts version **5.4.1,** users can **highlight** related data across multiple visualizations.

#### Functional Behavior

* Source — The visualization a user interacts with by selecting a data point.
* Targets — One or more visualizations that respond to the Source selection.
* Filter — Target visualizations reduce their displayed data to only the records that match the Source selection.
* Highlight — Target visualizations retain all data but visually emphasize the matching portion, preserving overall context.

#### Configuring Source and Target Visualizations

1. Hover over the **visualization** you want to configure as the **Source**.
2. In the top-right corner, click **More (⋮)**.
3. Select **Select Target Visualizations.**
4. Choose one or more visualizations as **Targets** by enabling the **Highlight** option for the desired visualizations.

When a user selects a data point in the **Source** visualization, the corresponding data is highlighted in the configured **Target** visualizations. This enables users to explore relationships and identify matching data across charts.

The following **GIF** demonstrates the **Source-to-Target** Highlighting feature.

<figure><img src="../.gitbook/assets/Highlight.gif" alt=""><figcaption></figcaption></figure>

#### Removing Target Visualizations

1. On the Source visualization, click **More (⋮**) and select **Edit Target Visualizations.**
2. Click the selected Target visualizations to remove them.
3. Click Apply to save the changes.
