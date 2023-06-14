# Installing the Terminology Checker plugin

1. In Oxygen XML Author 24.x+ (25.x), go to **Help > Install new add-ons**.

2. In the **Show add-ons from** dropdown, select the **Default Update Site** option.

3. Enter or paste https://www.oxygenxml.com/InstData/Addons/default/updateSite.xml in the Show add-ons from field or select it from the drop-down menu

4. Select **Terminology Checker** from the list, click **Next**, read the end-user license agreement, select the **I accept all terms** of the end-user license agreement option, and click **Finish**

![install_tc_oa_1](https://github.com/hotlanta/doc_review_automation/blob/main/images/install_terminology_checker.png)

5. Restart Oxygen XML Author.

For more details, see the [official Oxygen XML Author documentation](https://www.oxygenxml.com/doc/versions/25.0/ug-author/topics/terminology-checker-addon.html?hl=terminology%2Cchecker%2Cadd-on)

# Configuring Terminology Checker

1. Clone the [review_automation](https://github.com/hotlanta/doc_review_automation) repository, for example, to `C:\git\` (unless it is already cloned :)).

2. In Oxygen XML Author 24.x+ (25.x), go to **Options > Preferences**.

3. Under **Plugins > Terminology Checker**, check what the default project terminology folder is.

   ![config_tc_oa_1](https://github.com/hotlanta/doc_review_automation/blob/main/images/terminology_checker_config_kriszta.png)

4. Copy the `review_automation\oxygen_xml_plugin_terminology_checker\terminology_checker.xml` to the default project terminology folder.

5. Add your actual **Vale styles** folder location to the **Additional terminology folder** field. In the following example, it is `C:\git\review_automation\oxygen_xml_plugin_terminology_checker\Vale_styles`.

   ![config_tc_oa_2](https://github.com/hotlanta/doc_review_automation/blob/main/images/terminology_checker_config.png)

6. Add **Terminology Checker** window

   ![terminalchck_window](https://github.com/hotlanta/doc_review_automation/blob/main/images/terminologychecker_window.png)

# Using Terminology Checker

## Procedure to check a single file

Switch to the **Terminology Checker** window to see the warning and error messages, which can also be highlighted by color in the file by configuring the proper preference options.

The following figure shows the **Terminology Helper** panel in Oxygen with the result of terminology checks.

   ![use_tc_oa_1](https://github.com/hotlanta/doc_review_automation/blob/main/images/terminology_checker_usage.png)

Example summary:

- The problems found in the open DITA file are mostly warnings (marked with yellow).
- One suggestion for change is also listed (with `information` severity marked with blue).
- No matches are found with `error` severity (that would be marked with red).

## Procedure to check all of the files in a dita map

Right click on dita map and select **Check terminology**.

   ![terminologycheckerditamap](https://github.com/hotlanta/doc_review_automation/blob/main/images/terminologychecker_ditamap.png)

Click on an error in the results panel to open the associated topic file in the main panel and resolve the issue.

   ![terminologycheckerditamapresults](https://github.com/hotlanta/doc_review_automation/blob/main/images/terminologychecker_ditamap_results.png)

For more details, see [Oxygen Author documentation](https://www.oxygenxml.com/doc/versions/24.0/ug-author/topics/terminology-checker-addon.html).