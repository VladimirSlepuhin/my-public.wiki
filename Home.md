Welcome to the my-public wiki!
Some new line

`
const getParam = (paramName) => {
	for (var i = 0; i < process.argv.length; i++) {
		if (process.argv[i] === "--" + paramName) {
			return process.argv[i + 1];
		}
	}
	return undefined;
}
`