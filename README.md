# مكتبة ttp_templates للغة APL

مكتبة ttp_templates للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `ttp_templates`.

## التثبيت

```
عمار مكتبة تحميل ttp_templates
```

أو من داخل مشروعك:

```apl
استورد ttp_templates
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `ttp_templates`، فلازم تكون متسطبة:

```
pip install ttp_templates
```

## الكلمات اللي بتضيفها

**102 عنصراً عربياً** (الدوال: 102، الثوابت: 0).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `تب_تيمبلاتيس_تب_تيمبلاتيس_بارس_اوتبوت` | `ttp_templates.ttp_templates.parse_output` | دالة |
| `تب_تيمبلاتيس_تب_تيمبلاتيس_جلب_تيمبلات` | `ttp_templates.ttp_templates.get_template` | دالة |
| `تب_تيمبلاتيس_تب_تيمبلاتيس_قائمة_تيمبلاتيس` | `ttp_templates.ttp_templates.list_templates` | دالة |
| `تب_تيمبلاتيس_تب_تيمبلاتيس_قائمة_تيمبلاتيس_ريفس` | `ttp_templates.ttp_templates.list_templates_refs` | دالة |
| `تب_تيمبلاتيس_تب_تيمبلاتيس_قائمة_جيتير_بلاتفورمس` | `ttp_templates.ttp_templates.list_getter_platforms` | دالة |
| `تب_تيمبلاتيس_تب_تيمبلاتيس_هل_جيتير_سوبورتيد` | `ttp_templates.ttp_templates.is_getter_supported` | دالة |
| `تب_تيمبلاتيس_وتيلس_ا_10_بروسيس_شو_رونينج_إعداد_قسّم_إعداد_كل_بيب_سيكتيون_ينتيرفاك_ترانسفورم_ينتيرفاسيس_إعداد` | `ttp_templates.utils.a10_process_show_running_config_partition_config_all_pipe_section_interface.transform_interfaces_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_ا_10_بروسيس_شو_رونينج_إعداد_قسّم_إعداد_كل_بيب_ينك_راوتير_بجب_ترانسفورم_بجب_اسنس` | `ttp_templates.utils.a10_process_show_running_config_partition_config_all_pipe_inc_router_bgp.transform_bgp_asns` | دالة |
| `تب_تيمبلاتيس_وتيلس_ا_10_بروسيس_شو_لدب_نيغبورس_ترانسفورم_لدب_نيغبورس` | `ttp_templates.utils.a10_process_show_lldp_neighbors.transform_lldp_neighbors` | دالة |
| `تب_تيمبلاتيس_وتيلس_ا_10_بروسيس_شو_هاردوار_ترانسفورم_ينفينتوري` | `ttp_templates.utils.a10_process_show_hardware.transform_inventory` | دالة |
| `تب_تيمبلاتيس_وتيلس_ا_10_بروسيس_شو_يب_بجب_نيغبورس_ترانسفورم_بجب_نيغبورس` | `ttp_templates.utils.a10_process_show_ip_bgp_neighbors.transform_bgp_neighbors` | دالة |
| `تب_تيمبلاتيس_وتيلس_ا_10_بروسيس_شو_ينتيرفاسيس_ترانسفورم_ينتيرفاسيس_ستاتوس` | `ttp_templates.utils.a10_process_show_interfaces.transform_interfaces_status` | دالة |
| `تب_تيمبلاتيس_وتيلس_اريستا_يوس_بروسيس_شو_بجب_نيغبورس_فرف_كل_بيب_جسون_ترانسفورم_بجب_نيغبورس` | `ttp_templates.utils.arista_eos_process_show_bgp_neighbors_vrf_all_pipe_json.transform_bgp_neighbors` | دالة |
| `تب_تيمبلاتيس_وتيلس_اريستا_يوس_بروسيس_شو_رونينج_إعداد_بيب_تضمين_كومونيتي_قائمة_ترانسفورم_كومونيتي_ليستس` | `ttp_templates.utils.arista_eos_process_show_running_config_pipe_include_community_list.transform_community_lists` | دالة |
| `تب_تيمبلاتيس_وتيلس_اريستا_يوس_بروسيس_شو_رونينج_إعداد_سيكتيون_راوتير_بجب_ترانسفورم_بجب_اسنس` | `ttp_templates.utils.arista_eos_process_show_running_config_section_router_bgp.transform_bgp_asns` | دالة |
| `تب_تيمبلاتيس_وتيلس_اريستا_يوس_بروسيس_شو_رونينج_إعداد_سيكتيون_فرب_ترانسفورم_فرب_إعداد` | `ttp_templates.utils.arista_eos_process_show_running_config_section_vrrp.transform_vrrp_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_اريستا_يوس_بروسيس_شو_رونينج_إعداد_سيكتيون_فرف_ترانسفورم_فرفس_إعداد` | `ttp_templates.utils.arista_eos_process_show_running_config_section_vrf.transform_vrfs_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_اريستا_يوس_بروسيس_شو_رونينج_إعداد_سيكتيون_فلان_ترانسفورم_فلانس_إعداد` | `ttp_templates.utils.arista_eos_process_show_running_config_section_vlan.transform_vlans_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_اريستا_يوس_بروسيس_شو_رونينج_إعداد_سيكتيون_ينتيرفاك_ترانسفورم_ينتيرفاسيس_إعداد` | `ttp_templates.utils.arista_eos_process_show_running_config_section_interface.transform_interfaces_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_اريستا_يوس_بروسيس_شو_لدب_نيغبورس_ديتيل_بيب_جسون_ترانسفورم_لدب_نيغبورس` | `ttp_templates.utils.arista_eos_process_show_lldp_neighbors_detail_pipe_json.transform_lldp_neighbors` | دالة |
| `تب_تيمبلاتيس_وتيلس_اريستا_يوس_بروسيس_شو_يب_ارب_فرف_كل_بيب_جسون_ترانسفورم_اريستا_يوس` | `ttp_templates.utils.arista_eos_process_show_ip_arp_vrf_all_pipe_json.transform_arista_eos` | دالة |
| `تب_تيمبلاتيس_وتيلس_اريستا_يوس_بروسيس_شو_ينتيرفاسيس_ترانسفورم_ينتيرفاسيس_ستاتوس` | `ttp_templates.utils.arista_eos_process_show_interfaces.transform_interfaces_status` | دالة |
| `تب_تيمبلاتيس_وتيلس_اريستا_يوس_بروسيس_شو_ينفينتوري_بيب_جسون_ترانسفورم_ينفينتوري` | `ttp_templates.utils.arista_eos_process_show_inventory_pipe_json.transform_inventory` | دالة |
| `تب_تيمبلاتيس_وتيلس_بجب_كومونيتيس_هل_كونكريت_كومونيتي` | `ttp_templates.utils.bgp_communities.is_concrete_community` | دالة |
| `تب_تيمبلاتيس_وتيلس_بينج_ترانسفورم_بينج` | `ttp_templates.utils.ping.transform_ping` | دالة |
| `تب_تيمبلاتيس_وتيلس_جونبير_جونوس_بروسيس_شو_بجب_نيغبور_بيب_ديسبلي_جسون_ترانسفورم_بجب_نيغبورس` | `ttp_templates.utils.junper_junos_process_show_bgp_neighbor_pipe_display_json.transform_bgp_neighbors` | دالة |
| `تب_تيمبلاتيس_وتيلس_جونيبير_جونوس_بروسيس_شو_ارب_نو_ريسولف_بيب_ديسبلي_جسون_ترانسفورم_جونيبير_جونوس` | `ttp_templates.utils.juniper_junos_process_show_arp_no_resolve_pipe_display_json.transform_juniper_junos` | دالة |
| `تب_تيمبلاتيس_وتيلس_جونيبير_جونوس_بروسيس_شو_تشاسيس_هاردوار_بيب_جسون_ترانسفورم_ينفينتوري` | `ttp_templates.utils.juniper_junos_process_show_chassis_hardware_pipe_json.transform_inventory` | دالة |
| `تب_تيمبلاتيس_وتيلس_جونيبير_جونوس_بروسيس_شو_كونفيجوراتيون_بوليسي_خيارات_كومونيتي_بيب_ديسبلي_ضبط_ترانسفورم_كومونيتي_سيتس` | `ttp_templates.utils.juniper_junos_process_show_configuration_policy_options_community_pipe_display_set.transform_community_sets` | دالة |
| `تب_تيمبلاتيس_وتيلس_جونيبير_جونوس_بروسيس_شو_كونفيجوراتيون_بيب_ديسبلي_ضبط_بيب_طابق_اوتونوماوس_سيستيم_ترانسفورم_بجب_اسنس` | `ttp_templates.utils.juniper_junos_process_show_configuration_pipe_display_set_pipe_match_autonomous_system.transform_bgp_asns` | دالة |
| `تب_تيمبلاتيس_وتيلس_جونيبير_جونوس_بروسيس_شو_كونفيجوراتيون_بيب_ديسبلي_ضبط_بيب_طابق_فرب_ترانسفورم_فرب_إعداد` | `ttp_templates.utils.juniper_junos_process_show_configuration_pipe_display_set_pipe_match_vrrp.transform_vrrp_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_جونيبير_جونوس_بروسيس_شو_كونفيجوراتيون_راوتينج_ينستانسيس_بيب_ديسبلي_ضبط_ترانسفورم_فرفس_إعداد` | `ttp_templates.utils.juniper_junos_process_show_configuration_routing_instances_pipe_display_set.transform_vrfs_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_جونيبير_جونوس_بروسيس_شو_كونفيجوراتيون_فلانس_بيب_ديسبلي_ضبط_ترانسفورم_فلانس_إعداد` | `ttp_templates.utils.juniper_junos_process_show_configuration_vlans_pipe_display_set.transform_vlans_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_جونيبير_جونوس_بروسيس_شو_كونفيجوراتيون_ينتيرفاسيس_بيب_ديسبلي_ضبط_ترانسفورم_ينتيرفاسيس_إعداد` | `ttp_templates.utils.juniper_junos_process_show_configuration_interfaces_pipe_display_set.transform_interfaces_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_جونيبير_جونوس_بروسيس_شو_لدب_نيغبورس_ديتيل_بيب_ديسبلي_جسون_ترانسفورم_لدب_نيغبورس` | `ttp_templates.utils.juniper_junos_process_show_lldp_neighbors_detail_pipe_display_json.transform_lldp_neighbors` | دالة |
| `تب_تيمبلاتيس_وتيلس_جونيبير_جونوس_بروسيس_شو_ينتيرفاسيس_ترانسفورم_ينتيرفاسيس_ستاتوس` | `ttp_templates.utils.juniper_junos_process_show_interfaces.transform_interfaces_status` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_اسا_بروسيس_شو_ارب_ترانسفورم_سيسكو_اسا` | `ttp_templates.utils.cisco_asa_process_show_arp.transform_cisco_asa` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_اسا_بروسيس_شو_بجب_نيغبورس_ترانسفورم_بجب_نيغبورس` | `ttp_templates.utils.cisco_asa_process_show_bgp_neighbors.transform_bgp_neighbors` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_اسا_بروسيس_شو_ينتيرفاك_ترانسفورم_ينتيرفاسيس_ستاتوس` | `ttp_templates.utils.cisco_asa_process_show_interface.transform_interfaces_status` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_كسر_بروسيس_شو_ارب_فرف_كل_ترانسفورم_سيسكو_كسر` | `ttp_templates.utils.cisco_xr_process_show_arp_vrf_all.transform_cisco_xr` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_كسر_بروسيس_شو_بجب_نيغبورس_ترانسفورم_بجب_نيغبورس` | `ttp_templates.utils.cisco_xr_process_show_bgp_neighbors.transform_bgp_neighbors` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_كسر_بروسيس_شو_ربل_كومونيتي_ضبط_ترانسفورم_كومونيتي_سيتس` | `ttp_templates.utils.cisco_xr_process_show_rpl_community_set.transform_community_sets` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_كسر_بروسيس_شو_رونينج_إعداد_فرف_ترانسفورم_فرفس_إعداد` | `ttp_templates.utils.cisco_xr_process_show_running_config_vrf.transform_vrfs_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_كسر_بروسيس_شو_رونينج_إعداد_فورمال_راوتير_فرب_ترانسفورم_فرب_إعداد` | `ttp_templates.utils.cisco_xr_process_show_running_config_formal_router_vrrp.transform_vrrp_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_كسر_بروسيس_شو_رونينج_إعداد_ينتيرفاك_ترانسفورم_ينتيرفاسيس_إعداد` | `ttp_templates.utils.cisco_xr_process_show_running_config_interface.transform_interfaces_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_كسر_بروسيس_شو_شغّل_فورمال_بيب_ينك_لوكال_اسبيب_ريموت_اس_ترانسفورم_بجب_اسنس` | `ttp_templates.utils.cisco_xr_process_show_run_formal_pipe_inc_local_aspipe_remote_as.transform_bgp_asns` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_كسر_بروسيس_شو_شغّل_فورمال_ينتيرفاك_بيب_ينك_ينكابسولاتيونبيبيبفي_ترانسفورم_فلانس_إعداد` | `ttp_templates.utils.cisco_xr_process_show_run_formal_interface_pipe_inc_encapsulationpipebvi.transform_vlans_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_كسر_بروسيس_شو_لدب_نيغبورس_ديتيل_ترانسفورم_لدب_نيغبورس` | `ttp_templates.utils.cisco_xr_process_show_lldp_neighbors_detail.transform_lldp_neighbors` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_كسر_بروسيس_شو_ينتيرفاسيس_ترانسفورم_ينتيرفاسيس_ستاتوس` | `ttp_templates.utils.cisco_xr_process_show_interfaces.transform_interfaces_status` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_كسر_بروسيس_شو_ينفينتوري_ترانسفورم_ينفينتوري` | `ttp_templates.utils.cisco_xr_process_show_inventory.transform_inventory` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_نكسوس_بروسيس_شو_رونينج_إعداد_بجب_ترانسفورم_بجب_اسنس` | `ttp_templates.utils.cisco_nxos_process_show_running_config_bgp.transform_bgp_asns` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_نكسوس_بروسيس_شو_رونينج_إعداد_بيب_سيكتيون_فرف_كونتيكست_ترانسفورم_فرفس_إعداد` | `ttp_templates.utils.cisco_nxos_process_show_running_config_pipe_section_vrf_context.transform_vrfs_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_نكسوس_بروسيس_شو_رونينج_إعداد_ربم_ترانسفورم_كومونيتي_ليستس` | `ttp_templates.utils.cisco_nxos_process_show_running_config_rpm.transform_community_lists` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_نكسوس_بروسيس_شو_رونينج_إعداد_فربف_3_ترانسفورم_فرب_إعداد` | `ttp_templates.utils.cisco_nxos_process_show_running_config_vrrpv3.transform_vrrp_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_نكسوس_بروسيس_شو_رونينج_إعداد_فلان_ترانسفورم_فلانس_إعداد` | `ttp_templates.utils.cisco_nxos_process_show_running_config_vlan.transform_vlans_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_نكسوس_بروسيس_شو_رونينج_إعداد_ينتيرفاك_ترانسفورم_ينتيرفاسيس_إعداد` | `ttp_templates.utils.cisco_nxos_process_show_running_config_interface.transform_interfaces_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_نكسوس_بروسيس_شو_لدب_نيغبورس_ديتيل_ترانسفورم_لدب_نيغبورس` | `ttp_templates.utils.cisco_nxos_process_show_lldp_neighbors_detail.transform_lldp_neighbors` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_نكسوس_بروسيس_شو_يب_ارب_ديتيل_فرف_كل_بيب_جسون_ترانسفورم_سيسكو_نكسوس` | `ttp_templates.utils.cisco_nxos_process_show_ip_arp_detail_vrf_all_pipe_json.transform_cisco_nxos` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_نكسوس_بروسيس_شو_يب_بجب_نيغبورس_فرف_كل_ترانسفورم_بجب_نيغبورس` | `ttp_templates.utils.cisco_nxos_process_show_ip_bgp_neighbors_vrf_all.transform_bgp_neighbors` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_نكسوس_بروسيس_شو_ينتيرفاك_ترانسفورم_ينتيرفاسيس_ستاتوس` | `ttp_templates.utils.cisco_nxos_process_show_interface.transform_interfaces_status` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_نكسوس_بروسيس_شو_ينفينتوري_بيب_جسون_بريتي_ترانسفورم_ينفينتوري` | `ttp_templates.utils.cisco_nxos_process_show_inventory_pipe_json_pretty.transform_inventory` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_يوس_بروسيس_شو_رونينج_إعداد_بيب_تضمين_كومونيتي_قائمة_ترانسفورم_كومونيتي_ليستس` | `ttp_templates.utils.cisco_ios_process_show_running_config_pipe_include_community_list.transform_community_lists` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_يوس_بروسيس_شو_رونينج_إعداد_بيب_سيكتيون_راوتير_بجب_ترانسفورم_بجب_اسنس` | `ttp_templates.utils.cisco_ios_process_show_running_config_pipe_section_router_bgp.transform_bgp_asns` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_يوس_بروسيس_شو_رونينج_إعداد_بيب_سيكتيون_فلان_ترانسفورم_فلانس_إعداد` | `ttp_templates.utils.cisco_ios_process_show_running_config_pipe_section_vlan.transform_vlans_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_يوس_بروسيس_شو_رونينج_إعداد_بيب_سيكتيون_ينتيرفاك_ترانسفورم_ينتيرفاسيس_إعداد` | `ttp_templates.utils.cisco_ios_process_show_running_config_pipe_section_interface.transform_interfaces_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_يوس_بروسيس_شو_رونينج_إعداد_فرف_ترانسفورم_فرفس_إعداد` | `ttp_templates.utils.cisco_ios_process_show_running_config_vrf.transform_vrfs_config` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_يوس_بروسيس_شو_لدب_نيغبورس_ديتيل_ترانسفورم_لدب_نيغبورس` | `ttp_templates.utils.cisco_ios_process_show_lldp_neighbors_detail.transform_lldp_neighbors` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_يوس_بروسيس_شو_يب_ارب_ترانسفورم_سيسكو_يوس` | `ttp_templates.utils.cisco_ios_process_show_ip_arp.transform_cisco_ios` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_يوس_بروسيس_شو_يب_بجب_كل_نيغبورس_ترانسفورم_بجب_نيغبورس` | `ttp_templates.utils.cisco_ios_process_show_ip_bgp_all_neighbors.transform_bgp_neighbors` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_يوس_بروسيس_شو_ينتيرفاسيس_ترانسفورم_ينتيرفاسيس_ستاتوس` | `ttp_templates.utils.cisco_ios_process_show_interfaces.transform_interfaces_status` | دالة |
| `تب_تيمبلاتيس_وتيلس_سيسكو_يوس_بروسيس_شو_ينفينتوري_ترانسفورم_ينفينتوري` | `ttp_templates.utils.cisco_ios_process_show_inventory.transform_inventory` | دالة |
| `تب_تيمبلاتيس_وتيلس_فورتينيت_بروسيس_جلب_راوتير_معلومات_بجب_نيغبورس_ترانسفورم_بجب_نيغبورس` | `ttp_templates.utils.fortinet_process_get_router_info_bgp_neighbors.transform_bgp_neighbors` | دالة |
| `تب_تيمبلاتيس_وتيلس_فورتينيت_بروسيس_دياجنوس_يب_ارب_قائمة_ترانسفورم_فورتينيت` | `ttp_templates.utils.fortinet_process_diagnose_ip_arp_list.transform_fortinet` | دالة |
| `تب_تيمبلاتيس_وتيلس_لينوكس_بروسيس_يب_ادريس_شو_ترانسفورم_ينتيرفاسيس` | `ttp_templates.utils.linux_process_ip_address_show.transform_interfaces` | دالة |
| `تب_تيمبلاتيس_وتيلس_لينوكس_بروسيس_يب_نيغ_شو_ترانسفورم_لينوكس` | `ttp_templates.utils.linux_process_ip_neigh_show.transform_linux` | دالة |
| `تب_تيمبلاتيس_وتيلس_موديلس_ارب_ريكورد` | `ttp_templates.utils.models.ArpRecord` | دالة |
| `تب_تيمبلاتيس_وتيلس_موديلس_بجب_اسن_ريكورد` | `ttp_templates.utils.models.BgpAsnRecord` | دالة |
| `تب_تيمبلاتيس_وتيلس_موديلس_بجب_كومونيتي_ريكورد` | `ttp_templates.utils.models.BgpCommunityRecord` | دالة |
| `تب_تيمبلاتيس_وتيلس_موديلس_بجب_نيغبور_ريكورد` | `ttp_templates.utils.models.BgpNeighborRecord` | دالة |
| `تب_تيمبلاتيس_وتيلس_موديلس_بينج_ريكورد` | `ttp_templates.utils.models.PingRecord` | دالة |
| `تب_تيمبلاتيس_وتيلس_موديلس_فرب_ريكورد` | `ttp_templates.utils.models.VrrpRecord` | دالة |
| `تب_تيمبلاتيس_وتيلس_موديلس_فرف_ادريس_فاميلي_ريكورد` | `ttp_templates.utils.models.VrfAddressFamilyRecord` | دالة |
| `تب_تيمبلاتيس_وتيلس_موديلس_فرف_ادريس_فاميليس_ريكورد` | `ttp_templates.utils.models.VrfAddressFamiliesRecord` | دالة |
| `تب_تيمبلاتيس_وتيلس_موديلس_فرف_ريكورد` | `ttp_templates.utils.models.VrfRecord` | دالة |
| `تب_تيمبلاتيس_وتيلس_موديلس_فلان_ريكورد` | `ttp_templates.utils.models.VlanRecord` | دالة |
| `تب_تيمبلاتيس_وتيلس_موديلس_لدب_نيغبور_ريكورد` | `ttp_templates.utils.models.LldpNeighborRecord` | دالة |
| `تب_تيمبلاتيس_وتيلس_موديلس_يب_ادريس_ريكورد` | `ttp_templates.utils.models.IpAddressRecord` | دالة |
| `تب_تيمبلاتيس_وتيلس_موديلس_ينتيرفاك_إعداد_ريكورد` | `ttp_templates.utils.models.InterfaceConfigRecord` | دالة |
| `تب_تيمبلاتيس_وتيلس_موديلس_ينتيرفاك_ستاتوس_ريكورد` | `ttp_templates.utils.models.InterfaceStatusRecord` | دالة |
| `تب_تيمبلاتيس_وتيلس_موديلس_ينتيرفاك_ستاتوس_ريكورد_كالكولات_وتيليزاتيون` | `ttp_templates.utils.models.InterfaceStatusRecord.calculate_utilization` | دالة |
| `تب_تيمبلاتيس_وتيلس_موديلس_ينفينتوري_ريكورد` | `ttp_templates.utils.models.InventoryRecord` | دالة |
| `تب_تيمبلاتيس_وتيلس_ن_2_ج_كلي_ل_2_بيانات_جونيبير_جونوس_يكستراكت_لدب_بير` | `ttp_templates.utils.n2g_cli_l2_data_juniper_junos.extract_lldp_peer` | دالة |
| `تب_تيمبلاتيس_وتيلس_ن_2_ج_كلي_يب_بيانات_جونيبير_جونوس_بوستبروسيس` | `ttp_templates.utils.n2g_cli_ip_data_juniper_junos.postprocess` | دالة |
| `تب_تيمبلاتيس_وتيلس_نيتبوكس_بارس_اريستا_يوس_إعداد_أضف_ينتيرفاك_نوع` | `ttp_templates.utils.netbox_parse_arista_eos_config.add_interface_type` | دالة |
| `تب_تيمبلاتيس_وتيلس_نيتبوكس_بارس_جونيبير_جونوس_إعداد_بوستبروسيس` | `ttp_templates.utils.netbox_parse_juniper_junos_config.postprocess` | دالة |
| `تب_تيمبلاتيس_وتيلس_نيتبوكس_بارس_سيسكو_كسر_إعداد_أضف_ينتيرفاك_نوع` | `ttp_templates.utils.netbox_parse_cisco_xr_config.add_interface_type` | دالة |
| `تب_تيمبلاتيس_وتيلس_نيتبوكس_بارس_سيسكو_نكسوس_إعداد_أضف_ينتيرفاك_نوع` | `ttp_templates.utils.netbox_parse_cisco_nxos_config.add_interface_type` | دالة |
| `تب_تيمبلاتيس_وتيلس_نيتبوكس_بارس_وبينجير_إعداد_بروسيس_اوتبوت` | `ttp_templates.utils.netbox_parse_opengear_config.process_output` | دالة |
| `تب_تيمبلاتيس_وتيلس_نيتبوكس_بارس_وبينجير_إعداد_بروسيس_ينتيرفاك` | `ttp_templates.utils.netbox_parse_opengear_config.process_interface` | دالة |
| `تب_تيمبلاتيس_وتيلس_يانج_وبينكونفيج_لدب_سيسكو_كسر_بروسيس` | `ttp_templates.utils.yang_openconfig_lldp_cisco_xr.process` | دالة |
| `تب_تيمبلاتيس_وتيلس_يانج_وبينكونفيج_لدب_سيسكو_نكسوس_بروسيس` | `ttp_templates.utils.yang_openconfig_lldp_cisco_nxos.process` | دالة |
| `تب_تيمبلاتيس_وتيلس_يانج_وبينكونفيج_لدب_سيسكو_يوس_بروسيس` | `ttp_templates.utils.yang_openconfig_lldp_cisco_ios.process` | دالة |
