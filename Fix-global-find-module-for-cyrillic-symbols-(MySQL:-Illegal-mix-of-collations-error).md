Welcome All!
in CBController.php start from 306 line:

            `if(Request::get('q')) {`
			`$result->where(function($w) use ($columns_table, $request) {`
                `foreach($columns_table as $col) {`
                    `if(!$col['field_with']) continue;`
                    `if($col['is_subquery']) continue;`
                    `if(preg_match('/[\p{Cyrillic}]/u', Request::get("q")))`
                    `{`
                        `if ($col['type_data']!='date' && $col['type_data']!='datetime' && $col['type_data']!='timestamp')`
                            `$w->orwhere($col['field_with'],"like","%".Request::get("q")."%");`
                    `}`
                    `else`
                        `$w->orwhere($col['field_with'],"like","%".Request::get("q")."%");`
				`}`
			`});`
		`}`

Sorry, its my first message.