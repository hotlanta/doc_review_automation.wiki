
# Associating Schematron rules with a single DITA file

1. Clone the [doc_review_automation](https://github.com/hotlanta/doc_review_automation) repository, for example, to `C:\git\`.

2. In Oxygen XML Author 24.x+ (25.x), go to **Windows > Configure Toolbars** to add the **Associate Schema** option.

   ![add_sch_oa_1](https://github.com/hotlanta/doc_review_automation/blob/main/images/add_schematron_rule_oxygenauth.png)

3. In the toolbar, click the new **Associate Schema** icon.

   ![associate_sch_oa_1](https://github.com/hotlanta/doc_review_automation/blob/main/images/associate_schema_icon_oxygenauth.png)

4. Choose the `master_schematron_rules.sch` rule set from the folder dropdown, and click **OK**.

   ![use_sch_oa_1](https://github.com/hotlanta/doc_review_automation/blob/main/images/usage_schematron_rule_oxygenauth.png)

   **Note:** If you cloned the [doc_review_automation](https://github.com/hotlanta/doc_review_automation) repository to `C:\git\` in step 1, the `.sch` files are located in `C:\git\doc_review_automation\schematron_rules`. For more details, see the [list of the current rules](#list-of-the-current-rules).

# Associating Schematron rules with all DITA files

1. Copy all Schematron rules from [one of the source locations](#list-of-the-current-rules) to `C:\Program Files\Oxygen XML Author 24\frameworks\dita\styleguide\rules`.

   **Important:**

   - You need to provide administrator permission to be able to do this. Make sure you do not modify anything else within the Oxygen program folders.

   - Whenever Schematron rules are updated, you need to repeat this step.

2. Run Oxygen Author 24.x or 25.x as administrator.

   ![run_as_admin_sch_oa_1](https://github.com/hotlanta/doc_review_automation/blob/main/images/run_oxygen_as_admin.png)

3. Go to **Options > Preferences** and select **Document Type Association**.

4. Select **DITA** and click the **Edit** button to modify the existing framework.

5. Go to the **Validation** tab and edit the DITA validation scenario:

   ![edit_dita_frmwrk_sch_oa_1](https://github.com/hotlanta/doc_review_automation/blob/main/images/edit_dita_framework_oxygenauth.png)

6. Click **Add** and double-click the empty field in the **Schema** column.

   ![edit_dita_frmwrk_sch_oa_2](https://github.com/hotlanta/doc_review_automation/blob/main/images/dita_framework_edit_scenario_oxygenauth.png)

7. Select **Use custom schema**, add `${framework}/styleguide/rules/master_schematron_rules.sch` to the **URL** field, and click **OK** in all dialog boxes.

# List of the current rules

Available rule sets:

- `master_schematron_rules.sch`-> This includes all of the individual rules listed below.

Available rules:

- `broken_links_anchor.sch`
- `checks_list_complete_sentence.sch`
- `col_widths_proportional.sch`
- `duplicate_dita_topic_ref.sch`
- `enforce-comma.sch`
- `enforce-fig-and-table-title.sch`
- `enforce-no-extra-spaces.sch`
- `enforce-no-single-item-lists.sch`
- `enforce-numbers.sch`
- `enforce-sentence-case.sch`
- `enforce-shortdesc.sch`
- `scalefit.sch`
- `t75-inline-whitespace.sch`
- `xref_weblink_checks.sch`

# Validation error example

The following figure shows a .dita file where the the `shortdesc` element is added but empty. The `enforce-shortdesc.sch` Schematron rule detects this problem and Oxygen highlights the validation error with yellow underlines in the editing pane, yellow markers in the right vertical stripe.

![example_sch_oa_1](https://github.com/hotlanta/doc_review_automation/blob/main/images/example_schematron_rule_oxygenauth.png)