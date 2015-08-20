Welcome to the Wordpress Theme Customizer Extra Custom controls wiki!

Here I'll explain, how to add the custom controls to Wordpress customizer.

First you'll need `customizer.php`, a file where you'll put all your custom sections. A simple example looks something like this:

	<?php

	function customizer_admin_menu_link() {
	    add_menu_page( 'Customize', 'Customize Theme', 'edit_theme_options', 'customize.php', '', 'dashicons-art', 105 );
	}
	add_action ('admin_menu', 'customizer_admin_menu_link');

	require_once 'custom_controls.php';

	function my-theme_customize_register( $wp_customize ) {

		$wp_customize->get_setting( 'blogname' )->transport = 'postMessage';
		$wp_customize->get_setting( 'blogdescription' )->transport = 'postMessage';


		/**
		------------------------------------------------------------
		SECTION: General
		------------------------------------------------------------
		**/
		$wp_customize->add_section('section_general', array(
			'title'		=> esc_html__('General', 'my-theme'),
			'priority'	=> 0,
		));


			/**
			Boxed Body
			**/
			$wp_customize->add_setting('boxed_body', array(
				'default'     => false,
			));
			$wp_customize->add_control(new Toggle_Checkbox_Custom_control($wp_customize, 'boxed_body', array(
				'label'    		=> esc_html__('Boxed Body', 'my-theme'),
				'description'   => esc_attr__('Check this to enable boxed body layout. NOTICE: This option doesn\'t work with Sidebar header.', 'my-theme'),
				'section'  		=> 'section_general',
			)));

			/**
			Body Background
			**/
			$wp_customize->add_setting('bg_color', array(
				'default'     => '#ddd',
				'transport'	  => 'postMessage',
			));
			$wp_customize->add_control(new WP_Customize_Color_Control($wp_customize, 'bg_color', array(
				'label'      => esc_attr__('Background Color', 'my-theme'),
				'settings'   => 'bg_color',
				'section'    => 'section_general',
			)));


	        $wp_customize->add_setting( 'custom_bg_image', array(
	            'default'        => '',
	        ) );

	        $wp_customize->add_control( new WP_Customize_Image_Control( $wp_customize, 'custom_bg_image' , array(
				'label'      => esc_attr__('Background Image', 'my-theme'),
				'settings'   => 'custom_bg_image',
				'section'    => 'section_general',
	        )));


	        $wp_customize->add_setting( 'my-theme_background_repeat', array(
	            'default'        => 'no-repeat',
	        ) );

	        $wp_customize->add_control( 'my-theme_background_repeat', array(
	            'label'      => esc_attr__( 'Background Repeat', 'my-theme' ),
	            'section'    => 'section_general',
	            'type'       => 'select',
	            'choices'    => array(
	                'no-repeat'  => esc_attr__('No Repeat', 'my-theme'),
	                'repeat'     => esc_attr__('Tile', 'my-theme'),
	                'repeat-x'   => esc_attr__('Tile Horizontally', 'my-theme'),
	                'repeat-y'   => esc_attr__('Tile Vertically', 'my-theme'),
	            ),
	        ) );


	        $wp_customize->add_setting( 'my-theme_background_size', array(
	            'default'        => 'cover',
	        ) );

	        $wp_customize->add_control( 'my-theme_background_size', array(
	            'label'      => esc_attr__( 'Background Size', 'my-theme' ),
	            'section'    => 'section_general',
	            'type'       => 'select',
	            'choices'    => array(
	                'cover'  => esc_attr__('Cover', 'my-theme'),
	                'contain' => esc_attr__('Contain', 'my-theme'),
	            ),
	        ) );

	        $wp_customize->add_setting( 'my-theme_background_position', array(
	            'default'  => 'center center',
	        ) );

	        $wp_customize->add_control( 'my-theme_background_position', array(
	            'label'      => esc_attr__( 'Background Position', 'my-theme' ),
	            'section'    => 'section_general',
	            'type'       => 'select',
	            'choices'    => array(
	                'left top'       => esc_attr__( 'Left Top', 'my-theme' ),
	                'left center'     => esc_attr__( 'Left Center', 'my-theme' ),
	                'left bottom'      => esc_attr__( 'Left Bottom', 'my-theme' ),
	                'center top'       => esc_attr__( 'Center Top', 'my-theme' ),
	                'center center'     => esc_attr__( 'Center Center', 'my-theme' ),
	                'center bottom'      => esc_attr__( 'Center Bottom', 'my-theme' ),
	                'right top'       => esc_attr__( 'Right Top', 'my-theme' ),
	                'right center'     => esc_attr__( 'Right Center', 'my-theme' ),
	                'right bottom'      => esc_attr__( 'Right Bottom', 'my-theme' ),
	            ),
	        ) );

	        $wp_customize->add_setting( 'my-theme_background_attachment', array(
	            'default'        => 'fixed',
	        ) );

	        $wp_customize->add_control( 'my-theme_background_attachment', array(
	            'label'      => esc_attr__( 'Background Attachment', 'my-theme' ),
	            'section'    => 'section_general',
	            'type'       => 'select',
	            'choices'    => array(
	                'fixed'      => esc_attr__('Fixed', 'my-theme'),
	                'scroll'     => esc_attr__('Scroll', 'my-theme'),
	            ),
	        ) );

			/**
			Custom CSS
			**/
			$wp_customize->add_setting('custom_css', array(
				'default'     => '',
				'transport'   => 'postMessage',
			));
			$wp_customize->add_control('custom_css', array(
				'label'    => esc_html__('Custom CSS', 'my-theme'),
				'description'   => esc_html__('Here you can place additional CSS or CSS to override theme\'s styles', 'my-theme'),
				'type'     => 'textarea',
				'section'  => 'section_general',
			));

	}
	add_action('customize_register', 'my-theme_customize_register');

	function my_theme_customizer_live_preview(){
		wp_enqueue_script('my-theme-themecustomizer', get_template_directory_uri().'/inc/customizer/js/customizer.js', array('jquery', 'customize-preview'), '', true);
	}
	add_action( 'customize_preview_init', 'my_theme_customizer_live_preview' );

All your custom controls go to `custom_controls.php` file (in the above example). It's best for all the customizer related files be in a customizer folder, with css and js subfolders for .css and .js files you might need.

Any custom control is added by adding

    $wp_customize->add_control(new MY_NEW_Custom_control($wp_customize, 'control_name',
        array( /*labels and additional description goes here*/
    )));

This is pretty much it. There are tons of tutorials out there. For more info check these links out:

http://web-profile.com.ua/wordpress/docs/customization-api/
http://premium.wpmudev.org/blog/creating-custom-controls-wordpress-theme-customizer/
http://code.tutsplus.com/articles/custom-controls-in-the-theme-customizer--wp-34556
http://code.tutsplus.com/series/a-guide-to-the-wordpress-theme-customizer--wp-33722



